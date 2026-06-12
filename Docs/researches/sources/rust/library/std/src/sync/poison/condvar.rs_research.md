# Research: sources/rust/library/std/src/sync/poison/condvar.rs

## Purpose

`poison/condvar.rs` implements the stable poisoning condition variable. It blocks and wakes threads around a poisoning `MutexGuard`, returning `LockResult` so poison observed after re-locking is propagated to callers.

## Important APIs and Data Structures

- `Condvar` wraps `sys::Condvar`.
- `Condvar::new()` constructs a condition variable.
- `wait(guard)` atomically unlocks, blocks, re-locks, and returns `LockResult<MutexGuard<T>>`.
- `wait_while()` loops while a predicate returns true.
- Deprecated `wait_timeout_ms()` adapts to `wait_timeout()`.
- `wait_timeout()` returns `LockResult<(MutexGuard<T>, WaitTimeoutResult)>`.
- `wait_timeout_while()` loops with a total duration budget and predicate.
- `notify_one()` and `notify_all()` wake blocked waiters.
- `Debug` and `Default` are implemented.

## Control Flow

Wait methods take ownership of a poisoning `MutexGuard`. They extract the underlying platform mutex with `mutex::guard_lock`, wait on `sys::Condvar`, then query `mutex::guard_poison(&guard).get()` after the mutex has been reacquired. If poisoned, the guard is returned inside `PoisonError`; otherwise it is returned in `Ok`.

Predicate waits repeatedly evaluate the predicate under the mutex and call `wait` until false. Timed predicate waits track elapsed time from an initial `Instant` and stop with a timed-out result when no duration remains. Notifications delegate directly to the platform condvar and do not buffer permits.

## Dependencies

The implementation depends on `sys::Condvar`, poisoning `MutexGuard`, poison helpers and types (`LockResult`, `PoisonError`, `map_result`), `WaitTimeoutResult`, `Duration`, `Instant`, and formatting traits.

## Integration Points

This file backs stable `std::sync::Condvar` through `poison.rs` re-exports. It is tightly coupled to the poisoning mutex internals through `guard_lock` and `guard_poison`, and its result types match `std::sync::Mutex` poisoning behavior.

## Risks

Condition variables are susceptible to spurious wakeups, so predicate loops are required. Reusing one condvar with multiple mutexes over time may panic at runtime. Poison must be checked after re-locking; checking at the wrong point could miss panic-damaged invariants or report stale state. Deprecated `wait_timeout_ms()` must preserve its inverted boolean semantics.

## Test and Build Signals

Signals include stable condvar docs, wait/notify behavior, timeout and predicate-loop behavior, poison propagation after a mutex is poisoned, deprecated `wait_timeout_ms` compatibility, and platform tests for condvar/mutex association rules.
