# Research: sources/rust/library/std/src/sync/lazy_lock.rs

## Purpose

`lazy_lock.rs` implements `std::sync::LazyLock`, a thread-safe lazily initialized value for statics and fields. It is the synchronization-backed counterpart to `cell::LazyCell`.

## Important APIs and Data Structures

- `LazyLock<T, F>` contains a `Once` plus `UnsafeCell<Data<T, F>>`.
- `Data<T, F>` is a union-like storage shape holding either the initializer `F` or initialized `T` inside `ManuallyDrop`.
- Main APIs include `new`, `force`, `force_mut`, `get`, `get_mut`, `into_inner`, `Deref`, `DerefMut`, `Default`, `Debug`, and `From<T>`.
- Poisoning is unrecoverable; `panic_poisoned` is used after initializer failure.

## Control Flow

`force` calls `Once::call_once_force`, checks for prior poison, takes the initializer from `data.f`, runs it, and stores the result in `data.value`. `force_mut` can initialize through `&mut self` without blocking, using a guard that poisons the `Once` if the initializer panics. `get` and `get_mut` only return initialized values. `Drop` inspects the exclusive once state and drops either the initializer or the value.

## Dependencies

The file depends on `sync::Once`, `once::OnceExclusiveState`, `UnsafeCell`, `ManuallyDrop`, pointer reads, `Deref` traits, unwind-safety marker traits, and formatting.

## Integration Points

`LazyLock` is re-exported from `std::sync::mod.rs`, used in statics, and relies on `Once` for thread-safe one-time initialization. Its API aligns with `OnceLock`/`LazyCell` semantics while keeping a provided initializer closure.

## Risks

The unsafe storage invariant is central: only the active `Data` field may be read or dropped, and poison states must prevent observing uninitialized data. `force` must not return after a poisoned or panicking initializer. `into_inner` uses raw reads to avoid double-drop. Changes to `Once` state semantics could invalidate assumptions in `Drop`, `force_mut`, and `get_mut`.

## Test and Build Signals

Signals include doctests for lazy statics and mutation, sync tests for single initialization under concurrency, panic/poison behavior, `Drop` behavior for initialized and uninitialized locks, and Miri coverage for unsafe union-like access.
