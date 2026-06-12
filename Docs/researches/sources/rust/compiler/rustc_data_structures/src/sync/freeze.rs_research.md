# Research: sources/rust/compiler/rustc_data_structures/src/sync/freeze.rs

## Purpose
`FreezeLock<T>` allows mutable locked access during construction or mutation phases, then transitions permanently to frozen lock-free shared reads.

## Important APIs/Data Structures
`FreezeLock` stores `UnsafeCell<T>`, an `AtomicBool` frozen flag, and an `RwLock<()>` guarding writes. APIs include `new`, `frozen`, `with`, `clone`, `is_frozen`, `get`, `read`, `write`, `try_write`, and `freeze`. Guard types `FreezeReadGuard` and `FreezeWriteGuard` support deref and mapped guards.

## Control Flow
Reads skip locking when the frozen flag is set; otherwise they hold a read lock. Writes hold the write lock and fail if already frozen. `freeze` acquires the write lock if necessary, stores the frozen flag with release ordering, and returns a shared reference.

## Dependencies
The module depends on `UnsafeCell`, atomics, `NonNull`, sync `RwLock` guards, and dynamic marker traits.

## Integration Points
Data structures can use this when they are mutated during setup and then become read-only hot-path data. It implements `DynSync` when `T` satisfies dynamic send/sync bounds.

## Risks
The unsafe interior access relies on the frozen flag and lock ordering being correct. Calling `write` after freezing panics. The returned `&T` from `freeze` assumes no later mutation is possible.

## Test/Build Signals
No local tests are present; correctness depends on users and compiler concurrency tests.
