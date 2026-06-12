# Research: sources/rust/library/std/src/backtrace.rs

## Purpose
This module implements `std::backtrace::Backtrace`, providing stack capture, status reporting, lazy symbol resolution, and formatting.

## Important APIs/Data Structures
Public types are `Backtrace`, `BacktraceStatus`, and unstable `BacktraceFrame`. Internal structures include `Inner::{Unsupported, Disabled, Captured}`, `Capture { actual_start, frames }`, `RawFrame`, `BacktraceSymbol`, and `BytesOrWide`. Captured backtraces store frames in a `LazyLock<Capture, LazyResolve>` so symbolization is deferred.

## Control Flow
`Backtrace::enabled` caches environment-variable decisions from `RUST_LIB_BACKTRACE` and `RUST_BACKTRACE`. `capture` returns disabled unless enabled; `force_capture` ignores env vars. `create` locks backtrace state, records raw frames through `backtrace_rs::trace_unsynchronized`, marks the first frame after the capture entry point, and stores a lazy resolver. Formatting forces resolution, strips startup frames for short output, and prints symbols or raw instruction pointers.

## Dependencies
The module depends on `crate::backtrace_rs`, `crate::sys::backtrace` locking/path helpers, `crate::env`, `crate::panic::UnwindSafe`, `LazyLock`, atomics, formatting, and platform backtrace support.

## Integration Points
`std::backtrace` is used by users, error types, panic/OOM paths, and tests. It integrates with platform backtrace implementations and the bundled `backtrace` crate copy.

## Risks
Backtrace capture and symbol resolution are platform-sensitive and can be expensive. Environment state is cached after first use. Global locking is required by the backtrace backend. Formatting stability matters because tests assert debug output.

## Test/Build Signals
`#[cfg(test)] mod tests` pulls in `backtrace/tests.rs`. Broader signals include std backtrace tests, panic output tests, and target-specific builds with and without symbolization support.
