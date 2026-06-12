# Research: sources/rust/library/core/src/sync/sync_view.rs

## Purpose

`sync_view.rs` defines `SyncView<T>`, an unstable transparent wrapper that can be shared across threads even when `T` itself is not `Sync`, while withholding shared access to non-`Sync` inner values. It is designed for values such as futures or coroutines that are used through exclusive access but may be stored in otherwise shared state.

The central safety idea is that `&SyncView<T>` exposes no way to reach `&T` unless `T: Sync`; however, `&mut SyncView<T>` can always produce exclusive access to `T`.

## Important APIs/Data Structures

- `SyncView<T: ?Sized>` is `#[repr(transparent)]` over `inner: T`.
- `unsafe impl<T: ?Sized> Sync for SyncView<T>` is justified by the restricted shared-access API.
- Construction and extraction APIs:
  - `SyncView::new(t)` wraps a sized value.
  - `SyncView::into_inner(self)` consumes the wrapper.
  - `SyncView::from_mut(&mut T)` and `SyncView::from_pin_mut(Pin<&mut T>)` create wrapper views without allocation.
- Pin APIs:
  - `as_pin_mut(Pin<&mut Self>) -> Pin<&mut T>` is available for all `T`.
  - `as_pin(Pin<&Self>) -> Pin<&T>` is available only when `T: Sync`.
- Trait implementations preserve wrapper behavior for `Default`, `From`, function traits, async function traits, `Future`, `Coroutine`, `AsMut`, and gated `AsRef`.
- Shared-observation traits such as `Clone`, `Copy`, `PartialEq`, `Eq`, `Hash`, `PartialOrd`, and `Ord` require `T: Sync`.
- `Debug` deliberately does not expose the inner value.

## Control Flow

Construction stores `T` directly in the transparent wrapper. Exclusive-access paths go from `&mut SyncView<T>` or `Pin<&mut SyncView<T>>` to the underlying `T`, using pointer casts or unchecked pin projection justified by the transparent layout and structural pinning rule.

Shared-access paths are split. For non-`Sync` `T`, a shared `&SyncView<T>` cannot produce `&T`, so unconditional `Sync` is harmless. For `T: Sync`, `as_pin`, `AsRef`, comparison, hashing, cloning, copying, and callable `Fn`/`AsyncFn` forwarding can use shared access safely.

Callable and async trait impls forward invocation to the inner value. `FnOnce` and `AsyncFnOnce` consume the wrapper through `into_inner`; `FnMut` and `AsyncFnMut` use `as_mut`; `Fn` and `AsyncFn` require `F: Sync` and use `as_ref`. `Future::poll` and `Coroutine::resume` project pinned mutable access and delegate directly to the inner future or coroutine.

## Dependencies

- `core::pin::Pin` supports structural pin projection.
- `core::future::Future`, `core::task::{Context, Poll}`, and async function traits integrate with async execution.
- `core::ops::{Coroutine, CoroutineState}` integrates with coroutine support.
- `core::marker::{StructuralPartialEq, Tuple}` supports pattern/equality and call trait arguments.
- `core::fmt`, `core::cmp::Ordering`, and `core::hash` support formatting, ordering, and hashing traits.
- `core::clone::TrivialClone` is used for an internal hidden clone marker implementation.

## Integration Points

- `sync/mod.rs` reexports this type as `core::sync::SyncView` behind `exclusive_wrapper`.
- Async runtimes or library state machines can use `SyncView<F>` to make a containing structure `Sync` when `F` is only accessed mutably.
- `Future::poll` and coroutine forwarding make the wrapper transparent to executor-style code that already has pinned exclusive access.
- The call trait implementations allow wrapped closures and async closures to remain callable under the same access restrictions.

## Risks

- The unconditional `unsafe impl Sync` depends on never adding shared access to non-`Sync` inner values.
- Derived trait impls would be unsound for some traits because they might use shared inner access without a `T: Sync` bound; the file manually implements these traits.
- Pin projection uses `unsafe` and relies on `repr(transparent)` plus the documented structural pinning behavior.
- `from_mut` and `from_pin_mut` rely on layout equivalence between `T` and `SyncView<T>`.
- Future API changes around async function traits, const trait impls, or coroutine traits can affect this unstable wrapper.

## Test/Build Signals

- Compile-fail examples should confirm non-`Sync` futures prevent ordinary wrapper structs from being `Sync`.
- Positive examples with `#![feature(exclusive_wrapper)]` should confirm `SyncView` lets such structs satisfy `Sync`.
- Trait tests should verify shared trait impls exist only under `T: Sync` and mutable/pinned forwarding works for non-`Sync` futures.
- Miri or unsafe-code review should focus on pin projection and pointer casts in `from_mut`/`from_pin_mut`.
- Rustdoc and feature-gate tests should keep the entire API behind `exclusive_wrapper` except for internal dependencies.
