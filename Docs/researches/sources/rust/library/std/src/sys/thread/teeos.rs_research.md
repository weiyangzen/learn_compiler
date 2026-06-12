# Research: sources/rust/library/std/src/sys/thread/teeos.rs

## Purpose
`thread/teeos.rs` implements pthread-style threading for TeeOS with target-specific stack-size handling. It wraps `pthread_create`, `pthread_join`, detach-on-drop, yielding, and sleeping.

## Important APIs/Data Structures
- `DEFAULT_MIN_STACK_SIZE` is `8 * 1024`.
- `Thread { id: libc::pthread_t }`.
- `Thread::new`, `join`, and `into_id`.
- `Drop` detaches unjoined threads.
- Free functions `yield_now` and `sleep`.
- Local `min_stack_size` returns target-specific minimum stack size.

## Control Flow
`Thread::new` configures pthread attributes, rounds/raises stack size as needed, boxes `ThreadInit`, and starts a trampoline. The trampoline initializes Rust thread state and runs the closure. Join consumes the handle and waits on `pthread_join`; dropping a handle detaches it.

## Dependencies
- `libc` pthread APIs and TeeOS PAL configuration.
- `ThreadInit`, `Duration`, `ManuallyDrop`, and allocation.

## Integration Points
- Selected by `thread/mod.rs` for `target_os = "teeos"`.
- Uses pthread synchronization backends selected for TeeOS in sync modules.

## Risks
- Thread init box must be reclaimed if pthread creation fails.
- Stack-size validation must match TeeOS pthread constraints.
- Drop-detach means abandoning a handle forfeits join result and cleanup timing.

## Test/Build Signals
- TeeOS builds should test spawn/join, failed spawn cleanup, detach-on-drop, sleep, and yield.
