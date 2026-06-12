# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/handlers/dispatch.rs

## Purpose
This file routes raw LSP requests and notifications to typed rust-analyzer handler functions. It centralizes parameter extraction, snapshot creation, task-pool scheduling, cancellation behavior, panic recovery, and response conversion.

## Important APIs/data structures
`RequestDispatcher` holds the current optional request and mutable `GlobalState`. It provides `on_sync_mut`, `on_sync`, `on`, `on_with_vfs_default`, `on_identity`, `on_latency_sensitive`, `on_fmt_thread`, and `finish`. `NotificationDispatcher` handles notification routing through `on_sync_mut` and `finish`. `HandlerCancelledError`, `thread_result_to_response`, and `result_to_response` convert handler results, panics, `LspError`, and salsa `Cancelled` values into LSP responses or retry tasks.

## Control flow
Each dispatcher method tries to parse the current message for a concrete LSP method. Synchronous mutable handlers run on the main loop with `&mut GlobalState`. Synchronous read-only handlers run immediately on a `GlobalStateSnapshot` inside `catch_unwind`. Asynchronous handlers snapshot state and spawn work on the main task pool or formatting pool with a selected `ThreadIntent`. If VFS is not ready, some handlers return default or identity responses. On completion, a task returns a response, retries on cancellation when allowed, or sends a content-modified error.

## Dependencies
The file depends on `lsp_server`, `lsp_types`, `serde`, `ide_db::base_db::DbPanicContext`, salsa cancellation, `std::panic`, task pools through `main_loop::Task`, `GlobalState`, `GlobalStateSnapshot`, `LspError`, and version reporting for panic context.

## Integration points
Main-loop request and notification handling chains these dispatcher methods for all supported LSP methods. `GlobalState` supplies snapshots, pools, and response sending. Handler functions across the server rely on this file for consistent cancellation and error semantics.

## Risks
Misclassifying a handler as mutable, sync, latency-sensitive, or retryable can cause responsiveness issues or stale responses. Panics in mutable sync handlers are not caught. Returning defaults while the VFS is not ready can hide unavailable data from clients. Cancellation must not leak as an internal error unless retry is disallowed.

## Test/build signals
This file has no local tests, but it is covered indirectly by all request and notification handler tests. Strong signals include correct LSP invalid-params responses, method-not-found handling, cancellation retries, formatting behavior, and absence of uncaught read-only handler panics.
