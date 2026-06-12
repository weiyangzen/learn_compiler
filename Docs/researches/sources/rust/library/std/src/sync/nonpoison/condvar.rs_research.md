# Research: sources/rust/library/std/src/sync/nonpoison/condvar.rs

## Purpose

`nonpoison/condvar.rs` implements the experimental non-poisoning condition variable. It blocks and wakes threads around a nonpoison `MutexGuard` without returning `PoisonError` when a thread panics while holding the associated mutex.

## Important APIs and Data Structures

- `Condvar` wraps `sys::Condvar`.
- `Condvar::new()` constructs a condition variable.
- `wait(&self, guard: &mut MutexGuard<'_, T>)` atomically unlocks and later re-locks the associated mutex.
- `wait_while()` loops while a predicate returns true.
- `wait_timeout()` returns `WaitTimeoutResult`.
- `wait_timeout_while()` loops with a total duration budget based on `Instant::now()`.
- `notify_one()` and `notify_all()` wake one or all blocked waiters.
- `Debug` and `Default` are implemented for `Condvar`.

## Control Flow

Wait operations borrow a mutable nonpoison mutex guard, extract the underlying platform mutex with `mutex::guard_lock`, and call the platform condition variable. Timed waits convert the platform success flag into `WaitTimeoutResult`. Predicate-based waits repeatedly evaluate the predicate under the lock, wait, and re-check to handle spurious wakeups.

`wait_timeout_while()` records a start time, subtracts elapsed time on each loop, and returns timed-out when no duration remains. Notification methods delegate directly to the platform condition variable.

## Dependencies

The file depends on `crate::sys::sync::Condvar`, nonpoison `MutexGuard`, the nonpoison mutex helper `guard_lock`, `WaitTimeoutResult`, `Duration`, `Instant`, `DerefMut`, and formatting traits.

## Integration Points

It integrates specifically with `std::sync::nonpoison::MutexGuard`; mapped mutex guards are not accepted. It mirrors the public poison `Condvar` API shape where practical, but uses in-place mutable guard references and nonpoison result semantics.

## Risks

Condition variables can spuriously wake, so callers must keep predicate loops. The platform condvar may panic if reused with multiple mutexes over time. Since no poison state is reported, invariants damaged by a panic must be handled by user logic. The guard-lock extraction is unsafe-adjacent and assumes the provided guard really owns the lock for the wait duration.

## Test and Build Signals

Signals include feature-gated docs for `nonpoison_mutex` and `nonpoison_condvar`, tests for notify-one/all behavior, timeout and predicate-loop behavior, and compatibility with platform condvar restrictions.
