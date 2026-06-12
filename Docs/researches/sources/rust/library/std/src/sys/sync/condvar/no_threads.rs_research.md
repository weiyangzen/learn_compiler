# Research: sources/rust/library/std/src/sys/sync/condvar/no_threads.rs

## Purpose
`condvar/no_threads.rs` is the condition-variable fallback for targets without real threading. It provides the expected internal API while making waits either impossible or simple sleeps.

## Important APIs/Data Structures
- `pub struct Condvar {}` is zero-sized.
- `new()`, `notify_one()`, and `notify_all()` are no-op operations.
- `unsafe wait(&self, _mutex: &Mutex)` panics because an unbounded wait cannot complete on a no-thread target.
- `unsafe wait_timeout(&self, _mutex, Duration)` sleeps for the duration and returns `false`.

## Control Flow
Notifications do nothing because no other thread can be waiting. Timed waits call `thread::sleep(dur)` and report timeout. Untimed waits panic immediately instead of deadlocking forever.

## Dependencies
- `crate::sys::sync::Mutex` for API compatibility.
- `crate::thread::sleep` and `crate::time::Duration` for timed wait fallback.

## Integration Points
- Selected by `condvar/mod.rs` as the default fallback.
- Used by public condvar wrappers only on platforms that should not support inter-thread synchronization.

## Risks
- Selecting this backend for a target with real threads would break synchronization.
- The panic behavior for untimed wait is intentional but observable by programs that accidentally use condvars on unsupported targets.

## Test/Build Signals
- No-thread target builds should compile with no OS synchronization dependencies.
- Tests should assert timed wait returns false and untimed wait panics.
