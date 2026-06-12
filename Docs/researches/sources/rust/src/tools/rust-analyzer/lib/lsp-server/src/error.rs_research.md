# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/src/error.rs

## Purpose
This file defines error types used by the `lsp-server` public API: protocol-level failures and typed extraction failures for requests and notifications.

## Important APIs/Data Structures
- `ProtocolError(String, bool)` stores a human-readable message and whether the error came from a disconnected channel.
- `ProtocolError::new` constructs a normal protocol error inside the crate.
- `ProtocolError::disconnected` constructs the channel-disconnected variant.
- `ProtocolError::channel_is_disconnected` exposes the disconnected flag to callers.
- `ExtractError<T>` distinguishes `MethodMismatch(T)` from `JsonError { method, error }`.
- `std::error::Error` and `Display` are implemented for `ProtocolError`, `ExtractError<Request>`, and `ExtractError<Notification>`.

## Control Flow
Connection and message extraction code constructs these errors when protocol order is wrong, channels disconnect, a message method does not match the expected method, or JSON deserialization fails. Display implementations format concise diagnostics that include the failed method for extraction errors.

## Dependencies
The file depends on standard formatting/error traits, `serde_json::Error`, and crate-local `Request` and `Notification` types. It is re-exported from `src/lib.rs`.

## Integration Points
Callers receive `ProtocolError` from initialization and shutdown helpers, and `ExtractError` from typed request/notification extraction APIs in the message layer. The disconnected flag lets callers distinguish normal transport termination from other protocol violations.

## Risks
- `ProtocolError::new` is crate-private, so downstream code can inspect but not construct arbitrary protocol errors.
- `ProtocolError` equality includes the human message and disconnect flag, which is useful for tests but can make message changes observable.
- Display output for JSON errors is human-oriented, not structured telemetry.

## Test/Build Signals
`src/lib.rs` tests compare `ProtocolError` values for initialization behavior. Broader validation comes from `cargo test -p lsp-server` and any message extraction tests in sibling modules.
