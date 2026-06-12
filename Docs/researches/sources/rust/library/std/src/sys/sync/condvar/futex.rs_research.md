# Research: sources/rust/library/std/src/sys/sync/condvar/futex.rs

## Purpose
`condvar/futex.rs` implements `std` condition variables on platforms with the internal futex abstraction. It uses a monotonically changing futex counter to avoid lost notifications while releasing and reacquiring the associated mutex around waits.

## Important APIs/Data Structures
- `Condvar { futex: Futex }` stores the notification counter.
- `notify_one()` increments the counter and wakes one waiter.
- `notify_all()` increments the counter and wakes all waiters.
- `unsafe wait(&self, mutex: &Mutex)` and `unsafe wait_timeout(&self, mutex, Duration)` release the mutex, wait on the prior counter value, and relock.

## Control Flow
Waiters load the current futex counter, unlock the mutex, then call `futex_wait` with the loaded value. A notifier increments the counter before waking, so waiters that observe a changed value avoid sleeping on a stale condition. After wake or timeout, the waiter locks the mutex again before returning to the caller.

## Dependencies
- `crate::sys::futex::{Futex, futex_wait, futex_wake, futex_wake_all}`.
- `crate::sys::sync::Mutex` for unlock/relock pairing.
- `crate::time::Duration` for timed waits.

## Integration Points
- Re-exported by `condvar/mod.rs` for futex-capable targets including modern Windows, Linux, Android, BSD variants, Fuchsia, atomics-enabled wasm, Hermit, and Motor.
- Used under public `std::sync::Condvar` after poisoning and guard management in higher layers.

## Risks
- Correctness depends on callers holding the mutex and tolerating spurious wakeups.
- Counter wraparound is theoretically possible, so futex equality must only be used as a lost-wakeup mitigation rather than a condition predicate.
- Mutex unlock before wait is unsafe and must remain ordered with the futex wait path.

## Test/Build Signals
- Futex-backed target builds should exercise notify-one, notify-all, timeout, and spurious wake behavior.
- Stress tests should include notification races where notify happens immediately before a waiter parks.
