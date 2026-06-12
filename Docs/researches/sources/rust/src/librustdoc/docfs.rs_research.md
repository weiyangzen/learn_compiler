# Research: sources/rust/src/librustdoc/docfs.rs

## Purpose
This file defines rustdoc's small filesystem abstraction for writing generated files. Its main purpose is to allow asynchronous writes, especially on Windows where antivirus scanning can make synchronous file creation slow.

## Important APIs/data structures
- `PathError` is a trait for constructing path-aware errors.
- `DocFS` stores `sync_only`, an optional error sender, and a `ThreadPool`.
- `DocFS::new` sizes the pool from available parallelism with a minimum of two threads.
- `set_sync_only`, `close`, `create_dir_all`, and `write` are the exposed operations.

## Control flow
Directory creation is always synchronous to preserve ordering before writes. `write` either schedules `fs::write` on the thread pool and sends formatted errors over the channel, or performs a synchronous write and converts errors through `PathError`. `close` clears the sender and prevents further async writes. `Drop` joins the pool so pending writes complete before the filesystem wrapper is destroyed.

## Dependencies
This file depends on `std::fs`, `std::sync::mpsc::Sender`, `std::thread::available_parallelism`, `threadpool::ThreadPool`, and standard path/io types.

## Integration points
Render backends use this abstraction to write generated documentation files while collecting errors centrally. `error.rs` implements `PathError` for rustdoc's `Error`, providing a concrete error type for synchronous calls.

## Risks
Calling `write` after `close` panics in async mode because the sender is required. Async write errors are reported through a channel rather than the immediate return value, so callers must drain/check that channel elsewhere. Ordering is only explicitly preserved for directory creation, not between independent writes. Drop-time joining can delay shutdown if many writes are pending.

## Test/build signals
No local tests are present. Signals come from render-output tests and platform-specific behavior around generated file completeness and error reporting.
