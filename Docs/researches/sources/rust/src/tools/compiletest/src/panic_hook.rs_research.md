# Research: sources/rust/src/tools/compiletest/src/panic_hook.rs

## Purpose

`panic_hook.rs` installs a global panic hook that can redirect panic output into a thread-local capture buffer for executor-managed test threads, while delegating to the default hook for all other threads.

## Important APIs and Data Structures

- `install_panic_hook()` replaces the process panic hook.
- `set_capture_buf()` and `take_capture_buf()` manage a thread-local `Arc<Mutex<String>>`.
- `custom_panic_hook()` formats panic thread, location, payload, and optional backtrace.
- `trim_backtrace()` approximates short backtraces outside the default panic hook.

## Control Flow

Executor test threads set a capture buffer before running a test. On panic, the hook temporarily removes the buffer, writes panic information and a trimmed backtrace into it, then restores it. Without a buffer, the hook calls the saved default hook.

## Dependencies

The module depends on `std::panic`, `Backtrace`, thread names, environment variables, thread-local storage, `Arc<Mutex<String>>`, `LazyLock`, and formatting traits.

## Integration Points

`lib.rs` installs the hook once before execution. `executor.rs` sets and takes capture buffers around `catch_unwind()` and forwards captured panic text to the selected stderr sink.

## Risks

Backtrace trimming relies on frame-name string matching for `__rust_begin_short_backtrace` and `__rust_end_short_backtrace`. Nested panics during hook formatting fall back to the default hook because the buffer is temporarily removed. `RUST_BACKTRACE=full` bypasses trimming.

## Test and Build Signals

Signals include failed tests reporting panic messages in captured stdout/stderr JSON, default panic output still working outside executor threads, and useful short backtraces when `RUST_BACKTRACE=1`.
