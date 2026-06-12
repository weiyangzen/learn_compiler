# Research: sources/rustup/src/diskio/immediate.rs

## Purpose

This file implements the single-threaded disk IO executor used by rustup extraction. It is a simple fallback or diagnostic path that performs filesystem operations synchronously in the current thread while still implementing the shared `Executor` interface.

## Important APIs and Data Structures

`ImmediateUnpacker` implements `Executor`. `_IncrementalFileState` tracks completed chunk sizes, pending errors, the deferred `Item`, and whether an incremental file is finished. `IncrementalFileState` is an `Arc<Mutex<Option<_IncrementalFileState>>>`. `IncrementalFileWriter` owns an open file and submits incremental chunks into that shared state.

## Control Flow

Normal directory and complete-file items are executed immediately in `dispatch` using shared helpers from `diskio::mod`. Incremental files are different: `incremental_file_state` initializes shared state, `IncrementalFileWriter::new` opens the target file, and chunk submission writes data immediately. Non-empty chunks are written and recorded as completed; an empty chunk closes the file and marks the item finished. `completed` and `join` drain either chunk notifications or the final completed item.

## Dependencies

It depends on `std::fs::OpenOptions`, `File`, `Write`, `Arc`, `Mutex`, `Instant`, and shared diskio types: `CompletedIo`, `Executor`, `FileBuffer`, and `Item`.

## Integration Points

`diskio::get_executor` selects `ImmediateUnpacker` when effective IO thread count is zero/one or memory budget is too low for the threaded path. Package extraction code can use it through the same executor abstraction as threaded IO.

## Risks

Only one incremental file state is supported at a time; a second concurrent incremental setup is unreachable. Mutex poisoning is unwrapped. Errors during incremental writes are stored and returned later through the associated item, so callers must poll completions.

## Test/Build Signals

Shared tests in `diskio/test.rs` exercise immediate complete-file and incremental-file paths with `RUSTUP_IO_THREADS=1`, verifying written contents and zero buffer usage.
