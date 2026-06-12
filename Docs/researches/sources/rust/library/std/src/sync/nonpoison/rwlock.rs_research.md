# Research: sources/rust/library/std/src/sync/nonpoison/rwlock.rs

## Purpose

`nonpoison/rwlock.rs` implements an experimental reader-writer lock without poison tracking. It allows multiple concurrent readers or one writer, exposes mapped read/write guards, and provides value accessors over platform `sys::RwLock`.

## Important APIs and Data Structures

- `RwLock<T>` stores `sys::RwLock` and `UnsafeCell<T>`.
- `RwLockReadGuard<'a, T>` stores a `NonNull<T>` data pointer and platform lock reference.
- `RwLockWriteGuard<'a, T>` stores a reference to the owning `RwLock<T>`.
- `MappedRwLockReadGuard` and `MappedRwLockWriteGuard` store projected subfield pointers and the platform lock reference.
- Lock methods: `read`, `try_read`, `write`, and `try_write`.
- Ownership/access methods: `into_inner`, `get_mut`, `data_ptr`, `with`, and `with_mut`.
- Value accessors: `get_cloned`, `set`, and `replace`.
- Guard APIs include read/write `map` and `filter_map`, mapped guard remapping, and `RwLockWriteGuard::downgrade`.

## Control Flow

Read and write acquisition delegate to the platform lock and then construct the corresponding guard under unsafe contracts. `try_read` and `try_write` return `WouldBlock` if the platform cannot acquire immediately. Read guards unlock with `read_unlock()` on drop; write guards unlock with `write_unlock()`.

Write guard downgrade consumes the write guard, prevents its destructor with `forget`, calls the platform atomic `downgrade`, and returns a read guard. Mapping functions project protected data to subfields, suppress the original guard destructor with `ManuallyDrop`, and transfer unlocking responsibility to mapped guard drop.

## Dependencies

The implementation depends on `sys::RwLock`, `UnsafeCell`, `TryLockResult`, `WouldBlock`, `NonNull`, `PhantomData`, `ManuallyDrop`, `forget`, `mem`, `Deref`, `DerefMut`, and formatting traits.

## Integration Points

This file backs `std::sync::nonpoison::RwLock` re-exports. It mirrors the poisoning `RwLock` API surface where possible while omitting poison results. Its guard mapping feature shares the unstable `mapped_lock_guards` gate with mutex mapped guards.

## Risks

Unsafe guard constructors require the matching platform lock mode to be held. Read/write guard `!Send` behavior preserves platform unlock-on-same-thread constraints. Mapped guards use raw pointers and lifetime invariants to avoid aliasing issues. `downgrade` must be atomic to prevent an intervening writer. No poison tracking means writer panics do not mark data as suspect.

## Test and Build Signals

Signals include concurrent read/exclusive write behavior, try-lock `WouldBlock` behavior, writer-to-reader downgrade atomicity, mapped guard projection and drop-unlock tests, feature-gated value accessor tests, and trait-bound checks for lock and guard send/sync behavior.
