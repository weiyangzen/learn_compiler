# Research: sources/rust/library/std/src/sync/poison/rwlock.rs

## Purpose
Implements the poisoned `std::sync::RwLock` API, allowing many readers or one writer while tracking poison only for writer panics. It also provides read/write guard mapping and atomic downgrade from write to read mode.

## Important APIs/Data Structures
`RwLock<T>` contains `sys::RwLock`, `poison::Flag`, and `UnsafeCell<T>`. It defines `RwLockReadGuard`, `RwLockWriteGuard`, `MappedRwLockReadGuard`, and `MappedRwLockWriteGuard`. Methods include `read`, `try_read`, `write`, `try_write`, `clear_poison`, `into_inner`, `get_mut`, unstable value accessors, unstable `data_ptr`, guard `map`/`filter_map`, and stable `RwLockWriteGuard::downgrade`.

## Control Flow
Read paths acquire `inner.read()` and borrow the poison flag; read guard drops call `read_unlock` without updating poison. Write paths acquire `inner.write()` and create a poison guard; write guard drops update poison then call `write_unlock`. Downgrade forgets the write guard, calls the platform downgrade, then creates a read guard while ignoring already-poisoned status for the returned read guard.

## Dependencies
Depends on `crate::sys::sync::RwLock`, `crate::sync::poison`, `UnsafeCell`, `NonNull`, `ManuallyDrop`, `forget`, `LockResult`, and formatting traits.

## Integration Points
Backs `std::sync::RwLock` and its diagnostic items. The reader/writer priority policy is delegated to the platform lock. Mapped guards share the `mapped_lock_guards` feature with mutex.

## Risks
Platform fairness is unspecified, so recursive read/write patterns can deadlock. Poisoning only records writer panics. Guard mapping relies on raw pointers and careful destructor transfer. Downgrade correctness depends on platform atomic downgrade semantics.

## Test/Build Signals
Rustdoc examples cover normal read/write, poisoning, and downgrade. Build signals include stability attributes, diagnostic items, and feature gates. Tests should focus on poison asymmetry, mapped guards, downgrade atomicity, and `try_*` error mapping.
