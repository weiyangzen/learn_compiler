# Research: sources/rust/compiler/rustc_data_structures/src/sync/lock.rs

## Purpose
This module implements `Lock<T>`, a dynamic lock that uses no real synchronization in serial mode and a `parking_lot::RawMutex` in possible parallel mode.

## Important APIs/Data Structures
`Mode` selects `NoSync` or `Sync`. `Lock<T>` stores a fixed mode, a union of `Cell<bool>` or `RawMutex`, and `UnsafeCell<T>`. `LockGuard` unlocks according to its mode on drop. APIs include `new`, `into_inner`, `get_mut`, `try_lock`, unsafe `lock_assume`, `lock`, `with_lock`, `borrow`, and `borrow_mut`.

## Control Flow
Construction checks `mode::might_be_dyn_thread_safe()`. In no-sync mode, locking flips a `Cell<bool>` and panics if already locked. In sync mode, it delegates to `RawMutex`. Drop reverses the selected mode's lock state.

## Dependencies
The module uses `parking_lot::RawMutex`, `UnsafeCell`, `Cell`, `ManuallyDrop`, `hint::cold_path`, and dynamic marker traits.

## Integration Points
`Sharded`, sync facade exports, and compiler caches use this lock to avoid synchronization overhead in serial compiler runs.

## Risks
The unsafe `lock_assume` requires the caller to pass the same mode selected at construction. Union access and raw mutex unlock depend on that invariant. The type implements dynamic marker traits, not standard `Send`/`Sync` directly.

## Test/Build Signals
No local tests are present; debug formatting uses `try_lock` to show either data or `<locked>`.
