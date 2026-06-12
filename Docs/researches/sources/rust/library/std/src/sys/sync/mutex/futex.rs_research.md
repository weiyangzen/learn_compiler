# Research: sources/rust/library/std/src/sys/sync/mutex/futex.rs

## Purpose
`mutex/futex.rs` implements a compact mutex using the internal futex abstraction. It uses a three-state atomic word for unlocked, locked, and contended states and parks waiters only on the slow path.

## Important APIs/Data Structures
- `Mutex { futex: Futex }` where `Futex` is `futex::SmallFutex`.
- States: `UNLOCKED`, `LOCKED`, and `CONTENDED`.
- Public methods: `new()`, `try_lock()`, `lock()`, unsafe `unlock()`.
- Slow path waits with `futex_wait` and wakes with `futex_wake`.

## Control Flow
`try_lock` and the fast part of `lock` CAS `UNLOCKED` to `LOCKED`. If locking fails, the slow path marks the mutex contended, waits while it remains contended, and retries acquisition. Unlock swaps the state to `UNLOCKED`; if the old state was `CONTENDED`, one waiter is woken.

## Dependencies
- `crate::sys::futex::{SmallFutex, SmallPrimitive, futex_wait, futex_wake}`.
- Acquire/release atomics for synchronization.

## Integration Points
- Selected by `mutex/mod.rs` for futex-capable targets.
- Used by futex condvar waits, which call unsafe `Mutex::unlock()` before parking.

## Risks
- Unsafe unlock requires the caller to own the mutex.
- The contended-state protocol must avoid lost wakeups when a waiter races with unlock.
- Fairness is limited; a newly arriving thread can acquire before a woken waiter.

## Test/Build Signals
- Futex target tests should cover high contention, try-lock failure, and unlock wakeups.
- Race tests should exercise waiter arrival during unlock.
