# Research: sources/rust/library/std/src/sync/reentrant_lock.rs

## Purpose
Provides the unstable `ReentrantLock<T>` primitive, a lock that blocks other threads but lets the owning thread acquire recursively. It is designed for callback-style synchronization where re-entry would otherwise deadlock.

## Important APIs/Data Structures
`ReentrantLock<T>` stores a platform `sys::Mutex`, an owner `Tid`, a recursion `lock_count: UnsafeCell<u32>`, and the protected data. `ReentrantLockGuard` dereferences to `&T` only; there is no `DerefMut`. Public APIs include `new`, `lock`, unstable internal `try_lock`, `get_mut`, `into_inner`, `data_ptr`, `Default`, `From`, and formatting implementations.

## Control Flow
`lock` compares the current `ThreadId` with the recorded owner. If it matches, it increments `lock_count`; otherwise it locks the inner mutex, sets the owner, and initializes the count to one. Dropping a guard decrements the count and only clears the owner/unlocks the mutex when the count reaches zero.

## Dependencies
Uses `crate::sys::sync::Mutex`, `thread::current_id`, `ThreadId`, atomics, `UnsafeCell`, and unwind safety traits. The `Tid` implementation has separate paths for targets with and without 64-bit atomics.

## Integration Points
The file backs the unstable `std::sync::ReentrantLock` API and examples cite use by stdout-style locking. It deliberately expects interior mutability such as `RefCell` for mutations under recursive shared access.

## Risks
Recursive count overflow panics or makes `try_lock` fail. The non-64-bit atomic path relies on TLS address identity and relaxed ordering. Because guards expose shared references only, consumers must not assume exclusive mutable access.

## Test/Build Signals
Feature gate `reentrant_lock` and `std_internals` are the main build signals. Tests should cover recursive acquire/drop ordering, cross-thread blocking, `try_lock`, count overflow behavior, and non-64-bit target assumptions where possible.
