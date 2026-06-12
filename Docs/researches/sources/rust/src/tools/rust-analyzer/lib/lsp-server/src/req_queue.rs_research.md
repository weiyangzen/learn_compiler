# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/src/req_queue.rs

## Purpose
Maintains pending incoming and outgoing LSP requests so callers can match completions, detect outstanding work, and synthesize cancellation responses.

## Important APIs/data structures
`ReqQueue<I, O>` contains `Incoming<I>` and `Outgoing<O>`. Incoming pending state maps `RequestId` to caller-owned metadata. Outgoing pending state tracks a monotonically increasing `i32` id and maps ids to metadata. `Incoming::cancel` returns a JSON-RPC response with `ErrorCode::RequestCanceled`.

## Control flow
Incoming requests are registered by id, removed by `complete`, and optionally cancelled by removing the entry and constructing an error response. Outgoing registration assigns `next_id`, stores metadata, increments the counter, and returns a `Request` ready to send. Completion removes metadata by response id.

## Dependencies
Uses `std::collections::HashMap` and crate-local `Request`, `RequestId`, `Response`, `ResponseError`, and `ErrorCode`.

## Integration points
Designed for the server connection layer that sends requests to clients and receives client requests. The generic metadata lets rust-analyzer attach cancellation handles, method tags, or response handlers without this crate knowing those types.

## Risks
`next_id` is an `i32` and increments without overflow handling. Duplicate incoming ids overwrite prior metadata. `Incoming::is_completed` is a negative lookup, so callers must not treat unknown ids and already-completed ids differently without extra state.

## Test/build signals
No local tests in this file. It is exercised indirectly by lsp-server users that register requests and complete responses; important test signals would be cancellation response shape and id matching behavior.
