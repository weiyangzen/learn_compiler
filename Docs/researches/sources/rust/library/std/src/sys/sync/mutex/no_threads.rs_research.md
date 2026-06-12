# Research: sources/rust/library/std/src/sys/sync/mutex/no_threads.rs

## Purpose
`mutex/no_threads.rs` provides a minimal mutex backend for targets without real threading. It detects accidental recursive locking in a single thread without relying on OS primitives.

## Important APIs/Data Structures
- `Mutex { locked: Cell<bool> }`.
- `new()` initializes unlocked state.
- `lock()` asserts the mutex was not already locked.
- unsafe `unlock()` clears the flag.
- `try_lock()` sets the flag if clear and returns success.

## Control Flow
The mutex state is a `Cell<bool>` because no concurrent access exists on no-thread targets. Locking toggles the flag in process; unlock resets it. `Sync` is marked safe only because the target has no threads.

## Dependencies
- `crate::cell::Cell`.

## Integration Points
- Selected as fallback by `mutex/mod.rs`.
- Supports no-thread condvar and rwlock fallback APIs.

## Risks
- If selected for a threaded target, `Cell<bool>` would be data-racy and unsound.
- Recursive lock attempts panic via assertion rather than block.

## Test/Build Signals
- No-thread builds should require no OS synchronization symbols.
- Tests should cover lock/unlock and try-lock behavior in a single-thread context.
