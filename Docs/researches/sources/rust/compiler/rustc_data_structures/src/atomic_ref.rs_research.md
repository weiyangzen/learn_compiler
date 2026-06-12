# Research: sources/rust/compiler/rustc_data_structures/src/atomic_ref.rs

## Purpose

`atomic_ref.rs` wraps an `AtomicPtr` to store and swap only `'static` references while exposing the current value through `Deref`.

## Important APIs/Data Structures

- `AtomicRef<T>` contains `AtomicPtr<T>` plus `PhantomData<&'static T>`.
- `AtomicRef::new` initializes from a `'static` reference.
- `AtomicRef::swap` stores a new `'static` reference and returns the old one.
- `Deref` loads the current pointer as `&T`.

## Control Flow

Construction casts the static reference to a mutable raw pointer for storage. `swap` performs a sequentially consistent atomic swap and converts the returned pointer back to `&'static T`. `Deref` performs a sequentially consistent load and lends the referenced value for the caller's borrow.

## Dependencies

It depends only on `std::sync::atomic::{AtomicPtr, Ordering}`, `PhantomData`, and `Deref`.

## Integration Points

The type is useful for global compiler configuration or registries where the pointed-to value has static lifetime but can be atomically replaced.

## Risks

Safety relies on the API never accepting non-static references or null pointers. It does not manage ownership or destruction; values must outlive the process. `SeqCst` is conservative but can be stronger than necessary.

## Test/Build Signals

Build signals are straightforward type checking. Tests would swap between static values and assert dereference/readback stability under concurrent loads.
