# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/src/lib.rs

## Purpose
This file is the public facade for the `lsp-server` crate. It documents the crate model, declares internal modules, re-exports protocol/message/queue/error types, and implements the public `Connection` API for stdio, TCP, in-memory testing, initialization, and shutdown.

## Important APIs/Data Structures
- `Connection { sender, receiver }` is a pair of crossbeam channels carrying `Message` values.
- Constructors include `Connection::stdio`, `connect`, `listen`, and `memory`.
- Initialization APIs include `initialize_start`, `initialize_start_while`, `initialize_finish`, `initialize_finish_while`, `initialize`, and `initialize_while`.
- `handle_shutdown` responds to shutdown requests and waits for an exit notification.
- Re-exports expose `ExtractError`, `ProtocolError`, `ErrorCode`, `Message`, `Notification`, `Request`, `RequestId`, `Response`, `ResponseError`, `Incoming`, `Outgoing`, `ReqQueue`, and `IoThreads`.
- Tests cover initialization behavior around non-exit and exit notifications.

## Control Flow
Transport constructors create channels around stdio, TCP sockets, or paired in-memory channels. Initialization waits for an `initialize` request, ignoring non-exit notifications and responding to premature non-initialize requests with `ServerNotInitialized`. Finish sends an initialize response and waits for `initialized`. The `_while` variants poll with one-second timeouts and consult a caller-supplied running predicate, allowing signal-driven aborts. `initialize` composes start and finish. Shutdown sends an OK response to `shutdown`, waits up to 30 seconds for `exit`, and reports protocol errors for unexpected messages, timeout, or disconnection.

## Dependencies
The file depends on internal modules `error`, `msg`, `req_queue`, `socket`, and `stdio`; standard IO/network types; `crossbeam_channel` senders/receivers and receive errors; and `serde_json` for serialized initialization values. Tests depend on `lsp-types` method constants and `serde_json::to_value`.

## Integration Points
Language servers use this API as their lower-level protocol scaffold. The `minimal_lsp` example demonstrates consuming `Connection::stdio`, `initialize`, `handle_shutdown`, and message send/receive channels. The public re-exports make downstream code depend on `lsp_server` rather than internal module paths.

## Risks
- Several sends use `unwrap`, so unexpected channel closure during initialization can panic instead of returning `ProtocolError`.
- The initialization helper wraps `server_capabilities` inside `{ "capabilities": ... }`; callers needing additional initialize-result fields must use `initialize_start`/`initialize_finish`.
- Shutdown enforces a 30-second wait for `exit`, which is protocol-friendly but can block dispatch loops during abnormal clients.
- Synchronous channels make backpressure and blocking behavior a caller design concern.

## Test/Build Signals
Run `cargo test -p lsp-server` for unit tests and doctests, and build or run `examples/minimal_lsp.rs` for end-to-end API use. Tests in this file verify initialize-start handling for pre-initialize notifications and exit notifications.
