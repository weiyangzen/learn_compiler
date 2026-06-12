# Research: sources/rust/library/core/src/ptr/unique.rs

## Purpose

This file defines `core::ptr::Unique<T>`, an unstable internal wrapper around a non-null mutable pointer that additionally represents ownership and uniqueness of the referent. It exists for low-level abstractions such as `Box`, `Vec`, `String`, and maps, but the documentation directs most users toward `NonNull<T>` plus explicit ownership/thread-safety markers.

## Important APIs/data structures

- `pub struct Unique<T: PointeeSized>` is `#[repr(transparent)]` and stores `pointer: NonNull<T>` plus `PhantomData<T>`.
- The `NonNull<T>` field provides the non-null invariant and null-pointer optimization behavior. The `PhantomData<T>` field communicates logical ownership to drop checking without changing variance.
- Unsafe `Send` and `Sync` impls are conditional on `T: Send` and `T: Sync`, justified by the intended unaliased ownership invariant.
- `Unique<T: Sized>::dangling()` returns a well-aligned non-null dangling pointer for lazily allocated containers.
- `Unique<T: PointeeSized>` provides `new_unchecked`, `new`, `from_non_null`, `as_ptr`, `as_non_null_ptr`, `as_ref`, `as_mut`, and `cast`.
- Trait impls include `Clone`, `Copy`, `TrivialClone`, `CoerceUnsized`, `DispatchFromDyn`, `Debug`, `Pointer`, and const conversions from `&mut T` and `NonNull<T>`.

## Control flow

Construction is either checked or unchecked. `new_unchecked` delegates to `NonNull::new_unchecked`, requiring a non-null raw pointer. `new` delegates to `NonNull::new` and maps `Some(pointer)` into `Unique { pointer, _marker: PhantomData }`; null input returns `None`. `from_non_null` is an infallible const constructor.

Accessors unwrap the internal `NonNull`: `as_ptr` returns the raw mutable pointer and `as_non_null_ptr` returns the non-null wrapper. Reference methods delegate to `NonNull::as_ref` and `NonNull::as_mut`, binding the lifetime to `&self` or `&mut self`. `cast` reuses `NonNull::cast` and restores `PhantomData`.

Trait impl control flow is minimal: `Clone` returns `*self`, `Copy` is marker-only, formatting delegates to the raw pointer, and conversions rebuild `Unique` from `NonNull`.

## Dependencies

- Depends directly on `crate::ptr::NonNull` for representation and most pointer operations.
- Uses `crate::marker::{PhantomData, PointeeSized, Unsize}` for ownership/drop-check modeling, pointee bounds, and unsizing.
- Uses `crate::ops::{CoerceUnsized, DispatchFromDyn}` to support coercions through wrapper types.
- Uses `crate::clone::TrivialClone` and `crate::fmt` for internal clone and formatting support.

## Integration points

- Acts as an internal pointer type for owning containers that need non-null and uniqueness semantics.
- Converts from `NonNull<T>` and `&mut T`, and converts to raw/`NonNull` pointers for integration with pointer APIs.
- `CoerceUnsized` and `DispatchFromDyn` allow owning pointer containers built on `Unique<T>` to support unsized coercions.
- `Send`/`Sync` impls encode the assumption that wrappers using `Unique` uphold unaliased ownership.
- The file is explicitly unstable under `ptr_internals`, so it is an implementation detail rather than a public-stable design point.

## Risks

- The uniqueness and ownership invariants are not enforced by the type system; any abstraction using `Unique` must enforce them manually.
- `Unique` is `Copy`, which can make it easy to duplicate the pointer value while still claiming uniqueness unless higher-level code treats copies carefully.
- `Send`/`Sync` are only sound if the referenced data is truly unaliased and owned.
- `dangling` must not be used as an initialization sentinel because its address could coincide with a valid pointer; containers need separate length/capacity state.
- Unsafe reference conversion inherits all `NonNull` and raw-reference validity requirements.

## Test/build signals

- The file is mostly unstable/internal, so tests are likely indirect through containers and pointer internals rather than public API tests.
- Const conversion attributes (`const_convert`) and `ptr_internals` gates are important compiler/library build signals.
- Layout-sensitive tests may depend on `repr(transparent)` and `Option<Unique<T>>` using the non-null niche through `NonNull`.
- Thread-safety behavior should be validated through containers using `Unique`, especially `Send`/`Sync` auto-trait expectations.
