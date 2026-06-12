# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/src/msg.rs

## Purpose
Defines the JSON-RPC/LSP message model and wire framing used by the local `lsp-server` crate. It converts between Rust `Request`, `Response`, and `Notification` values and `Content-Length` framed JSON payloads.

## Important APIs/data structures
`Message` is an untagged enum over request, response, and notification payloads. `RequestId` wraps either an `i32` or `String`, preserving JSON-RPC id type distinctions in display output. `Request`, `Response`, `ResponseError`, `Notification`, and `ErrorCode` mirror JSON-RPC and LSP error conventions. `Message::read` and `Message::write` are the public framing APIs; `Request::extract` and `Notification::extract` validate method names and deserialize typed params.

## Control flow
Reads parse headers line by line until an empty CRLF line, require `Content-Length`, then read exactly that many bytes and deserialize JSON. Writes wrap the message with `jsonrpc: "2.0"`, serialize it, emit a content-length header, write bytes, and flush. Extraction first checks the method string and only then calls `serde_json::from_value`.

## Dependencies
Uses `serde`, `serde_json`, `serde_derive`, standard `io::{BufRead, Write}`, and crate-local `ExtractError`. Logging is via `log::debug`.

## Integration points
`stdio.rs` and `socket.rs` call `Message::read` and `Message::write` from reader/writer threads. Higher-level server logic can use `is_initialize`, `is_shutdown`, `is_initialized`, and `is_exit` to enforce LSP lifecycle transitions.

## Risks
Header parsing is strict about `\r\n`; peers using nonstandard line endings fail with `InvalidData`. `new_ok`, `Request::new`, and `Notification::new` unwrap serde conversion, so non-serializable values panic. Read-side deserialization rejects null ids even though JSON-RPC permits them for some malformed-id responses.

## Test/build signals
Inline tests cover missing versus explicit null params and serialization elision of null params. Build coverage requires serde features from the crate; transport tests depend on this file accepting standard LSP framing.
