# Research: sources/rust/library/std/src/sync/nonpoison/mutex.rs

## Purpose

`nonpoison/mutex.rs` implements an experimental mutual exclusion primitive that never enters a poisoned state after panics. It provides lock guards, mapped guards, value accessors, and raw data pointer access over a platform mutex plus `UnsafeCell<T>`.

## Important APIs and Data Structures

- `Mutex<T>` stores `sys::Mutex` and `UnsafeCell<T>`.
- `MutexGuard<'a, T>` holds a reference to the `Mutex<T>` and unlocks on drop.
- `MappedMutexGuard<'a, T>` holds a `NonNull<T>` subfield pointer plus the platform mutex reference.
- `Mutex::new`, `lock`, `try_lock`, `into_inner`, `get_mut`, `data_ptr`, and `with_mut`.
- Value accessors: `get_cloned`, `set`, and `replace`.
- Guard mapping APIs: `MutexGuard::map`, `MutexGuard::filter_map`, `MappedMutexGuard::map`, and `MappedMutexGuard::filter_map`.
- `guard_lock()` exposes the underlying `sys::Mutex` to the nonpoison condvar implementation.

## Control Flow

`lock()` blocks in `sys::Mutex::lock()` then constructs a guard with `MutexGuard::new`. `try_lock()` calls the platform nonblocking lock and returns `WouldBlock` on failure. Guard `Deref`/`DerefMut` access the protected data through `UnsafeCell`, and guard `Drop` unlocks the platform mutex.

Mapped guard construction projects a guard to a subfield by calling a user closure, storing the resulting pointer, and wrapping the original guard in `ManuallyDrop` so the lock remains held but the original guard does not unlock. Dropping the mapped guard unlocks the same platform mutex.

Value setters either replace under the lock and drop the old value after unlock when `T` needs drop, or assign directly for trivially dropped types.

## Dependencies

The implementation depends on `UnsafeCell`, `sys::Mutex`, `TryLockResult`, `WouldBlock`, `NonNull`, `PhantomData`, `ManuallyDrop`, `mem`, `Deref`, `DerefMut`, and formatting traits.

## Integration Points

This file backs `std::sync::nonpoison::Mutex` re-exports and supplies `guard_lock()` to `nonpoison::Condvar`. It parallels the poisoning mutex API but removes `LockResult`/`PoisonError` from acquisition paths.

## Risks

The unsafe guard construction assumes the platform lock was successfully acquired on the same thread. Guards are intentionally `!Send` for pthread-style portability. Mapped guards use raw pointers to avoid `noalias` issues; mapping closures must not leak references beyond the guard lifetime. `data_ptr()` shifts synchronization responsibility to the caller. Without poisoning, panics while holding the lock do not signal protected-data invariant damage.

## Test and Build Signals

Signals include lock/try_lock contention tests, drop-unlocks behavior, mapped guard projection tests, condvar interoperability through `guard_lock`, feature-gated value accessor tests, and trait-bound checks for `Send`/`Sync`/`!Send` guards.
