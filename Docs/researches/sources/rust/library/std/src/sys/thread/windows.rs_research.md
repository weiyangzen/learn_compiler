# Research: sources/rust/library/std/src/sys/thread/windows.rs

## Purpose
`thread/windows.rs` implements Rust thread operations on Windows using Win32 thread handles. It covers spawn, join, handle ownership, available parallelism, thread IDs, naming, sleeping, and yielding.

## Important APIs/Data Structures
- `DEFAULT_MIN_STACK_SIZE` is `2 * 1024 * 1024`.
- `Thread { handle: Handle }`.
- Methods `new`, `join`, `handle`, and `into_handle`.
- Free functions `available_parallelism`, `current_os_id`, `set_name`, unsafe `set_name_wide`, `sleep`, and `yield_now`.
- Uses `WaitableTimer` for precise sleeps when needed.

## Control Flow
`Thread::new` boxes `ThreadInit`, starts a Win32 thread with a trampoline, and wraps the returned handle. Join waits on the handle. Name setting converts to UTF-16 and calls the Windows naming API. Sleep converts durations to wait timeouts or waitable timers, and yield delegates to the scheduler.

## Dependencies
- Win32 bindings from `crate::sys::c` and handle wrappers.
- `WaitableTimer`, `dur2timeout`, `to_u16s`, and stack overflow support.
- `ThreadInit`, `CStr`, `Duration`, `Instant`, and `io`.

## Integration Points
- Selected by `thread/mod.rs` for `target_os = "windows"`.
- Windows sync backends use Windows-specific primitives selected separately in `sys/sync`.

## Risks
- Thread init box must be reclaimed if creation fails and consumed exactly once on success.
- Sleep timeout conversion must handle zero, infinite, and very large durations.
- Wide thread names are unsafe because callers must provide a valid UTF-16 slice.

## Test/Build Signals
- Windows tests should cover spawn/join, handle ownership transfer, name setting, sleep/yield, and available parallelism.
- Long-duration sleep tests should exercise waitable timer behavior.
