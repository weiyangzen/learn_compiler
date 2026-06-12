# Research: sources/rust/library/std/tests/sync/reentrant_lock.rs

## Purpose
This file tests `std::sync::ReentrantLock` behavior: recursive locking by the same thread, mutual exclusion against other threads, and nonblocking `try_lock` behavior.

## Important APIs/Data Structures
- `ReentrantLock::new`, `lock`, and `try_lock` are the APIs under test.
- `Arc<ReentrantLock<RefCell<i32>>>` combines shared ownership with interior mutability to demonstrate mutation while repeatedly reacquiring the lock on the owning thread.
- Spawned threads verify that a different thread cannot acquire while the original thread still holds the lock.

## Control Flow
`smoke` nests three `lock()` calls and checks that each guard dereferences correctly. `is_mutex` holds one lock, repeatedly reenters to accumulate values, then drops the outer guard so a child thread can observe the final value. `trylock_works` acquires the lock twice on the current thread and asserts another thread gets `None` from `try_lock`.

## Dependencies
The test uses `std::sync::{Arc, ReentrantLock}`, `std::cell::RefCell`, and `std::thread`. No project-local helpers are used.

## Integration Points
It validates the public standard-library synchronization API and its interaction with `RefCell`, thread ownership, and guard lifetime. It is especially relevant to implementations that track lock ownership by thread identity.

## Risks
The tests are small but depend on correct thread-owner recognition. A broken implementation could permit cross-thread `try_lock` while recursively allowing same-thread acquisition, or could deadlock on recursive acquisition.

## Test/Build Signals
All three functions are `#[test]` cases. Passing them indicates recursive acquisition, exclusion, and nonblocking failure for non-owner threads are preserved.
