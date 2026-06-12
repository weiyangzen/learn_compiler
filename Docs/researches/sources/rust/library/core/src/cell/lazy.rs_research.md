# Research: sources/rust/library/core/src/cell/lazy.rs

## Purpose

`cell/lazy.rs` implements `core::cell::LazyCell`, a non-thread-safe value initialized on first access. It provides lazy evaluation, explicit forcing, optional already-initialized construction, mutable forcing, and unrecoverable poisoning after initializer panic.

## Important APIs/Data Structures

- `State<T, F>` is the internal state machine with `Uninit(F)`, `Init(T)`, and `Poisoned`.
- `LazyCell<T, F = fn() -> T>` stores `state: UnsafeCell<State<T, F>>`.
- Stable APIs include `new`, `force`, `Deref`, `Debug`, and `Default`.
- Newer or unstable APIs include `force_mut`, `get`, `get_mut`, `DerefMut`, `into_inner`, and `From<T>`.
- `panic_poisoned` centralizes the panic for accesses after poisoning.

## Control Flow

Construction stores the initializer closure in `State::Uninit`. Shared forcing reads the state through `UnsafeCell`: initialized cells return the stored reference, uninitialized cells call `really_init`, and poisoned cells panic. `really_init` replaces `Uninit` with `Poisoned` before invoking the closure, which prevents reentrant successful initialization and preserves poison if the closure panics. On success, it writes `State::Init(data)` back through the raw `UnsafeCell` pointer and then creates a fresh shared borrow of the initialized state.

Mutable forcing gets exclusive access via `state.get_mut()`. Its cold initializer path reads the closure without dropping the old state, installs a `PoisonOnPanic` guard, runs the closure, writes `Init(data)`, forgets the guard, and returns a mutable reference to the stored value.

`get` and `get_mut` are non-forcing probes that return `Some` only for `Init`; uninitialized and poisoned states both return `None`. `into_inner` consumes the cell and returns `Ok(T)` for initialized, `Err(F)` for uninitialized, and panics for poisoned.

## Dependencies

The file depends on `super::UnsafeCell`, `crate::hint::unreachable_unchecked`, `Deref`, `DerefMut`, formatting, and memory utilities. It is integrated into `core::cell` by `cell.rs`.

## Integration Points

`LazyCell` is exposed as `core::cell::LazyCell` and `std::cell::LazyCell`. Its `Deref` and `DerefMut` implementations make ordinary dereference syntax trigger initialization. It is the single-threaded counterpart of `std::sync::LazyLock`, sharing the lazy-initialization concept but not synchronization.

## Risks

The central risks are reentrancy and panic safety. The state must be poisoned before running the initializer so nested accesses cannot observe an inconsistent `Uninit` closure. Raw writes must avoid double-dropping the closure or old state. Shared forcing invalidates intermediate references when it mutates through `UnsafeCell`, so the implementation must not reuse stale borrows after initialization. Since the type is not thread-safe, using it across threads would require additional synchronization outside this file.

## Test/Build Signals

Doctests cover lazy initialization, explicit `force`, `force_mut`, `get`, `get_mut`, `into_inner`, deref behavior, and already-initialized `From<T>`. Build signals include the `lazy_cell`, `lazy_deref_mut`, `lazy_get`, `lazy_cell_into_inner`, `from_wrapper_impls`, and const-default feature gates. Runtime tests should cover single initialization, repeated access, initializer panic poisoning, reentrant access panic, and mutable forcing.
