# Solana Execution Service: Jito Block Engine Integration

Low-latency, server-side transaction execution for Solana tokens on pump.fun and PumpSwap, written in Rust.

> This repository contains only the project overview and the code excerpts requested for our Jito Block Engine JSON-RPC UUID application. The service itself is proprietary and lives in a private repository.

## Overview

The service runs automated buy and sell execution for tokens on pump.fun's bonding curve and on PumpSwap. It runs on dedicated servers placed close to the Jito Block Engine regions it uses. When a trade is triggered, it builds the transaction from precompiled templates, signs it in-process with wallets held on the server, and submits it in parallel over several landing paths. The goal is to land the transaction in the earliest possible slot.

Jito's Block Engine is a core landing path:

| Path | Protocol | Use |
|---|---|---|
| `sendTransaction` | JSON-RPC over HTTPS POST (`/api/v1/transactions`), Base64 | Direct low-latency forwarding of signed transactions |
| `SearcherService/SendBundle` | gRPC | Tipped bundles that compete in the Jito auction |

Every submission is logged with its transaction signature or bundle ID and reconciled against on-chain status, so landing rate and latency are measured on each path.

![Transaction submission flow](docs/architecture.svg)

## Engineering highlights

- **Rust end to end.** Async runtime (tokio). HTTP connections are kept warm so the send path does not pay a TLS handshake.
- **In-process signing.** Transactions are signed in memory and encoded once. The same signed bytes are reused across paths, with no re-serialization.
- **Parallel, independent paths.** One slow path never blocks another.
- **Rate-limit aware.** HTTP 429 and JSON-RPC `-32097` responses are detected, and the affected path backs off instead of escalating penalties.
- **Full traceability.** Signatures, bundle IDs, response codes and per-path latency are logged for every submission.

## Why we are requesting a JSON-RPC UUID

Our JSON-RPC `sendTransaction` traffic is sent server to server. A UUID lets these requests be authenticated with the `x-jito-auth` header and run under the rate limit granted to that UUID, instead of the default limit.

## Security

- The UUID is read from the server environment and is never committed to source control.
- It is sent only in the `x-jito-auth` request header, never in the URL or in logs.
- Signing keys stay on our servers. No third party custodies them.

## UUID scope and usage

- **Transport.** The UUID is passed in the `x-jito-auth` request header. We deliberately do not use the alternative `?uuid=` query parameter, so the UUID never appears in URLs, proxy logs or access logs.
- **Applies to JSON-RPC only.** The UUID authenticates our JSON-RPC `sendTransaction` requests to `/api/v1/transactions`.
- **gRPC path is separate.** Our gRPC `SearcherService/SendBundle` client connects without the legacy keypair `auth-key`, so it neither uses nor depends on the JSON-RPC UUID.
- **Without a UUID.** Requests run under the default allowance of 1 request per second per IP per region. Each of our servers sends only to its own regional Block Engine.
- **On rate limiting.** HTTP 429 and `-32097` responses trigger a back-off on that path rather than a retry loop.

## 1) JSON-RPC UUID authentication (enabled once the UUID is issued)

The UUID is read as an optional value from the server environment. It is sent only in the `x-jito-auth` header of send requests and never in the URL. If no UUID is configured, requests go out exactly as they do today.

```rust
// config: optional UUID from the server environment
let jito_uuid: Option<String> = std::env::var("JITO_UUID")
    .ok()
    .map(|s| s.trim().to_string())
    .filter(|s| !s.is_empty());

// send path: attach x-jito-auth only when a UUID is configured
let mut req = http_client
    .post(&jito_sendtx_url)
    .header("Content-Type", "application/json");
if let Some(uuid) = &jito_uuid {
    req = req.header("x-jito-auth", uuid);
}
let res = req.body(body).send().await;
```

The Block Engine endpoint is derived from the regional Block Engine URL assigned to each server:

```rust
let jito_sendtx_url = cfg
    .jito_block_engine_url
    .as_ref()
    .map(|url| format!("{url}/api/v1/transactions"));
```

## 2) Transaction and bundle submission

The transaction is signed in-process and then Base64-encoded:

```rust
let message = &msg_buf[..len];
let signature = state.signing_key.sign(message);

let mut wire_tx = [0u8; WIRE_TX_MAX_BYTES];
wire_tx[0] = 1; // one signature
wire_tx[1..65].copy_from_slice(&signature.to_bytes());
wire_tx[65..65 + len].copy_from_slice(message);
let base64_wire_tx = BASE64.encode(&wire_tx[..65 + len]);
let raw_wire_tx = wire_tx[..65 + len].to_vec();
```

It is then submitted through JSON-RPC `sendTransaction` with Base64 encoding:

```rust
let body = format!(
    r#"{{"jsonrpc":"2.0","id":"buy-{id_suffix}","method":"sendTransaction","params":["{}",{{"encoding":"base64"}}]}}"#,
    signed.base64_wire_tx
);

let res = http_client
    .post(&jito_sendtx_url)
    .header("Content-Type", "application/json")
    .body(body)
    .send()
    .await;
// 429 / -32097 responses are detected and the path backs off before retrying.
```

Tipped bundles are submitted through gRPC `SendBundle`, and the returned bundle ID is logged for reconciliation:

```rust
let packet = Packet {
    data: raw_wire_tx,
    meta: Some(Meta { size: packet_size, addr: String::new(), port: 0, flags: None, sender_stake: 0 }),
};
let bundle = Bundle {
    header: Some(Header { ts: Some(prost_types::Timestamp {
        seconds: ts.as_secs() as i64, nanos: ts.subsec_nanos() as i32 }) }),
    packets: vec![packet],
};
let request = tonic::Request::new(SendBundleRequest { bundle: Some(bundle) });
let bundle_id = client.send_bundle(request).await?.into_inner().uuid;
```
