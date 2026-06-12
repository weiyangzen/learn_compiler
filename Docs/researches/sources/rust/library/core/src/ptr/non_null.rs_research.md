# Research: sources/rust/library/core/src/ptr/non_null.rs

## Purpose

This file implements `core::ptr::NonNull<T>`, a transparent, non-null, covariant wrapper around a raw mutable pointer. It provides the non-null pointer abstraction used by allocation-backed and intrusive data structures while preserving raw-pointer flexibility. The file covers construction, strict/exposed provenance, raw and reference access, casts, pointer arithmetic, memory operations, alignment, raw-slice helpers, formatting/comparison/hashing, unsizing, and conversions from references and `Unique<T>`.

## Important APIs/data structures

- `pub struct NonNull<T: PointeeSized>` is `#[repr(transparent)]` over a non-null `*const T` pattern type. The representation guarantees null-pointer optimization, making `Option<NonNull<T>>` layout-compatible with a nullable pointer.
- Negative impls `!Send` and `!Sync` document that `NonNull` itself does not prove aliasing safety; owning abstractions must add their own thread-safety guarantees.
- `NonNull<T: Sized>` includes `without_provenance`, `dangling`, `with_exposed_provenance`, `as_uninit_ref`, `as_uninit_mut`, and `cast_array`. `dangling` uses type alignment as a guaranteed non-zero, well-aligned sentinel pointer.
- `NonNull<T: PointeeSized>` includes `new_unchecked`, `new`, `from_ref`, `from_mut`, `from_raw_parts`, `to_raw_parts`, `addr`, `expose_provenance`, `with_addr`, `map_addr`, `as_ptr`, `as_ref`, `as_mut`, `cast`, `try_cast_aligned`, arithmetic, distance, memory, and alignment methods.
- Non-null arithmetic mirrors raw mutable pointer APIs for `offset`, `byte_offset`, `add`, `byte_add`, `sub`, `byte_sub`, `offset_from`, `byte_offset_from`, `offset_from_unsigned`, and `byte_offset_from_unsigned`. Wrapping arithmetic is intentionally omitted because it could wrap to null.
- Memory methods wrap `ptr::read`, volatile/unaligned reads, copy methods using `NonNull` endpoints, `drop_in_place`, write/volatile/unaligned writes, `replace`, and `swap`.
- Slice APIs include `NonNull<[T]>::slice_from_raw_parts`, `len`, `is_empty`, `as_non_null_ptr`, `as_mut_ptr`, `as_uninit_slice`, `as_uninit_slice_mut`, and `get_unchecked_mut`. Thin `NonNull<T>` also has `cast_slice`.
- Trait impls include `Clone`, `Copy`, `TrivialClone`, `CoerceUnsized`, `DispatchFromDyn`, `Debug`, `Pointer`, `Eq`, `PartialEq`, `Ord`, `PartialOrd`, `Hash`, and `From<Unique<T>>`, `From<&mut T>`, `From<&T>`.

## Control flow

Construction either proves non-nullness statically (`from_ref`, `from_mut`, `without_provenance`, `dangling`) or checks dynamically (`new`). `new_unchecked` uses `assert_unsafe_precondition!` to encode the non-null contract before transmuting the raw pointer into the transparent wrapper.

Address/provenance methods route through raw-pointer equivalents but lift addresses into `NonZero<usize>` and reconstruct results with `new_unchecked`, relying on non-zero input addresses to preserve the invariant. `as_ptr` transmutes `Self` back to `*mut T`, relying on transparent layout and equal `*const`/`*mut` layouts.

Reference methods directly dereference `as_ptr` after caller-provided safety guarantees. The shared form casts to const first to avoid mutable raw pointer dereference. Arithmetic methods call `intrinsics::offset` or raw-pointer byte operations and transmute the result back to `NonNull`, relying on in-allocation safety preconditions to rule out null results. `sub` special-cases ZSTs.

Slice construction uses `slice_from_raw_parts_mut` and wraps it in `NonNull::new_unchecked` because the data pointer is already non-null. Slice indexing delegates to `SliceIndex::get_unchecked_mut` on the raw slice pointer and rewraps the result as non-null based on in-bounds/dereferenceability requirements.

Formatting, comparison, ordering, and hashing all delegate to the underlying raw pointer.

## Dependencies

- Uses `crate::mem::{MaybeUninit, SizedTypeProperties, transmute}` and `crate::num::NonZero` for representation, ZST checks, and non-zero address APIs.
- Uses `crate::ptr::{self, Unique}` plus enclosing `super` metadata helpers for raw pointer operations and `Unique` conversion.
- Uses `crate::ub_checks::assert_unsafe_precondition` for `new_unchecked` contract checks.
- Uses `crate::marker::{Destruct, PointeeSized, Unsize}` and `crate::ops::{CoerceUnsized, DispatchFromDyn}` for pointee bounds and unsizing support.
- Uses `crate::slice::{self, SliceIndex}` for raw-slice conversion and unchecked slice indexing.
- Uses `crate::{fmt, hash, intrinsics, mem}` for formatting, hashing, pointer arithmetic, and representation operations.

## Integration points

- `NonNull` is a core building block for allocation and collection internals that need nullable optimization without exposing a nullable pointer state.
- It intentionally bridges `Unique<T>` and raw pointers: `Unique` can convert to `NonNull`, and `NonNull` exposes raw pointer methods for lower-level operations.
- `From<&T>` and `From<&mut T>` integrate references into raw-pointer data structures, but the documentation warns that mutation through a `NonNull` derived from `&T` is still UB outside `UnsafeCell`.
- Unsizing and dispatch-from-dyn impls let `NonNull<T>` participate in coercions from sized to unsized pointees, including slices and trait objects.
- Slice APIs integrate non-null pointer invariants with raw slice metadata and allocator APIs, especially for uninitialized allocations.
- Provenance APIs mirror raw-pointer strict/exposed provenance and must remain consistent with the broader `core::ptr` memory model.

## Risks

- `NonNull` is covariant, so abstractions that permit mutation through it may need explicit invariance markers such as `PhantomData<Cell<T>>`; the wrapper itself does not enforce this.
- `!Send`/`!Sync` mean safe wrapper types must make deliberate thread-safety decisions rather than relying on automatic raw-pointer behavior.
- `new_unchecked`, arithmetic, and slice/reference conversions can violate the non-null, provenance, allocation, alignment, initialization, or aliasing contracts if caller assumptions are wrong.
- `without_provenance` and exposed-provenance construction are subtle: addresses may be non-zero but still not dereferenceable or properly provenanced.
- Converting from `&T` can encourage mutation through a shared reference; this is documented as UB unless interior mutability applies.
- `drop_in_place` calls `ptr::drop_glue(self.as_mut())`, so it creates a mutable reference and requires the full mutable-reference validity contract.
- Wide-pointer equality, ordering, and hashing delegate to raw pointers and may inherit ambiguous metadata/address comparison behavior.

## Test/build signals

- Rustdoc examples cover construction, pointer arithmetic, slice construction, alignment, and uninitialized allocation patterns; feature gates such as `ptr_as_uninit`, `ptr_cast_slice`, and `slice_ptr_get` are important.
- Layout guarantees are part of public API: tests should assert `NonNull<T>` and `Option<NonNull<T>>` size/alignment for thin and wide pointers.
- Const-stability attributes on constructors, reference conversion, arithmetic, and slice length are build-sensitive and likely covered by library stability tests.
- Miri `track_caller` annotations and unsafe precondition assertions signal expected diagnostics for non-null and arithmetic UB.
- Absence of wrapping arithmetic is intentional; adding it would require proving non-null preservation or changing the type contract.
