# Research: sources/rust/library/std/src/sync/poison/mutex.rs

## Purpose
Defines the poisoned `std::sync::Mutex` public API, including the owning lock type, ordinary guards, mapped guards, poison recovery, and value accessors. It wraps a platform `sys::Mutex` and exposes safe RAII access to data stored in `UnsafeCell<T>`.

## Important APIs/Data Structures
`Mutex<T>` stores `inner: sys::Mutex`, `poison: poison::Flag`, and `data: UnsafeCell<T>`. Public methods include `new`, `lock`, `try_lock`, `is_poisoned`, `clear_poison`, `into_inner`, `get_mut`, unstable `get_cloned`/`set`/`replace`, and unstable `data_ptr`. `MutexGuard` unlocks on drop; `MappedMutexGuard` points at a subfield with `NonNull<T>` plus poison state.

## Control Flow
`lock` blocks in `self.inner.lock()` and then constructs a guard through `MutexGuard::new`, which checks the poison flag. `try_lock` only constructs the guard after `sys::Mutex::try_lock` succeeds. Guard drops first mark poison completion with `poison.done(...)`, then call `unlock`. Mapping uses `ManuallyDrop` to transfer unlock responsibility to the mapped guard.

## Dependencies
Depends on `crate::sys::sync`, `crate::sync::poison`, `LockResult`, `TryLockError`, `UnsafeCell`, `NonNull`, `ManuallyDrop`, and formatting traits.

## Integration Points
Used by `std::sync::Mutex` and by condition variable internals through `guard_lock` and `guard_poison`. The unstable mapped guards integrate with the shared `mapped_lock_guards` feature gate.

## Risks
Poisoning is advisory and cannot be used for unsafe-code soundness. Guard `!Send` portability is required for pthread-style unlock-on-same-thread rules. Mapped guards must avoid noalias violations and must not be used with condvars.

## Test/Build Signals
The source is covered by rustdoc examples, stability attributes, diagnostic items, and compile-time feature gates. Relevant tests would exercise poison propagation, `try_lock` error branches, mapped guard drop behavior, and value accessors.
