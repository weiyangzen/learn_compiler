# Research: sources/rust/library/core/src/ptr/const_ptr.rs

## Purpose

This file implements inherent methods and trait impls for immutable raw pointers, primarily `*const T`. It is the method-level surface for null checks, type and mutability casts, provenance-aware address manipulation, pointer metadata handling, pointer arithmetic, reads, copies, alignment queries, raw slice/array helpers, pointer comparisons, and `Default` for thin const raw pointers.

The implementation is intentionally close to compiler intrinsics and module-level `ptr` functions. Many methods are thin wrappers that preserve the public raw-pointer API while routing work through `intrinsics`, `ub_checks`, metadata helpers, or free functions in `core::ptr`.

## Important APIs and Data Structures

- `impl<T: PointeeSized> *const T`: the main API block for potentially wide const raw pointers.
- `is_null`: checks the data-pointer address only. In const evaluation it uses `guaranteed_eq(null_mut())` through `const_eval_select` and panics when nullness cannot be determined.
- `cast`, `cast_mut`, `try_cast_aligned`: type and mutability conversions, with `try_cast_aligned` guarding the target alignment through `is_aligned_to`.
- `with_metadata_of`, `to_raw_parts`: compose/decompose wide pointers via `from_raw_parts` and `metadata`.
- `addr`, `expose_provenance`, `with_addr`, `map_addr`, `mask`: strict and exposed provenance address APIs. `addr` extracts the address without exposing provenance, `with_addr` preserves provenance with `wrapping_byte_offset`, and `expose_provenance` behaves like a pointer-to-integer cast.
- Reference conversion APIs: `as_ref`, `as_ref_unchecked`, `as_uninit_ref`.
- Arithmetic APIs: `offset`, `byte_offset`, `wrapping_offset`, `wrapping_byte_offset`, `add`, `byte_add`, `sub`, `byte_sub`, and wrapping unsigned variants.
- Distance APIs: `offset_from`, `byte_offset_from`, `offset_from_unsigned`, `byte_offset_from_unsigned`.
- Pointer comparison probes: `guaranteed_eq` and `guaranteed_ne`, unstable const-eval-oriented APIs backed by `intrinsics::ptr_guaranteed_cmp`.
- Read/copy APIs: method wrappers around `ptr::read`, `read_volatile`, `read_unaligned`, `copy`, and `copy_nonoverlapping`.
- Alignment APIs: `align_offset`, `is_aligned`, `is_aligned_to`.
- Extra impl blocks for `*const T`, `*const MaybeUninit<T>`, `*const [T]`, and `*const [T; N]` provide `cast_uninit`, `cast_init`, `cast_slice`, raw slice length/access helpers, unchecked indexing, uninit slice references, and array/slice conversions.
- Trait impls: `PartialEq`, `Eq`, `Ord`, `PartialOrd` compare raw pointers by address; `Default` returns `ptr::null()` for thin const pointers.

## Control Flow

Most public methods are direct adapters:

- Cast methods return `self as _` or use `from_raw_parts` to rebuild metadata.
- Byte-based arithmetic casts through `*const u8`, applies element arithmetic, then reattaches original metadata with `with_metadata_of`.
- Safe wrapping arithmetic uses `intrinsics::arith_offset`; unsafe in-bounds arithmetic uses `intrinsics::offset` after caller-facing safety docs and optional runtime UB checks.
- Method forms of read/copy call the corresponding free functions from `ptr::mod.rs`.

Several methods contain important conditional flows:

- `is_null` uses `const_eval_select`: compile-time evaluation relies on `guaranteed_eq` and rejects unknown nullness with a panic; runtime uses `ptr.addr() == 0`.
- `offset`, `add`, `sub`, and `offset_from_unsigned` define small helper predicates used by `ub_checks::assert_unsafe_precondition!`. Runtime checks look for address overflow or ordering violations, while const branches usually return `true` so compile-time UB handling remains intrinsic-driven.
- `sub` returns `self` for zero-sized pointees; otherwise it negates the count through `intrinsics::unchecked_sub` before calling `intrinsics::offset`.
- Slice helpers use metadata rather than dereferencing: `(*const [T]).len()` returns `metadata(self)`, and `as_array` compares that length to `N` before casting the data pointer.
- `align_offset` validates that the requested alignment is a power of two, calls the module-private `align_offset`, and under Miri promises symbolic alignment for the adjusted pointer when a finite offset is returned.

## Dependencies

- `super::*` imports the parent `core::ptr` API surface, including metadata constructors, pointer functions, intrinsics, `MaybeUninit`, and UB helpers.
- `crate::intrinsics::const_eval_select` selects const/runtime implementations for checks.
- `crate::mem::{self, SizedTypeProperties}` supplies transmute, zero-sized-type information, and layout predicates.
- `crate::slice::{self, SliceIndex}` supports raw slice construction and unchecked indexing.
- `crate::cmp::Ordering::{Equal, Greater, Less}` supports pointer ordering impls.
- Compiler intrinsics used through `intrinsics` include `offset`, `arith_offset`, `ptr_mask`, `ptr_guaranteed_cmp`, and unchecked arithmetic.

## Integration Points

- The file is included by `ptr/mod.rs` as `mod const_ptr`, making methods available on raw pointer primitives.
- It depends on metadata primitives from `ptr/metadata.rs` through `metadata`, `from_raw_parts`, and `Pointee`.
- It mirrors many operations in `mut_ptr.rs` for mutable raw pointers and delegates shared behavior to free functions in `ptr/mod.rs`.
- Stability and diagnostic attributes connect methods to the Rust public API, const-stability tracking, feature gates, and compiler diagnostics.
- The doc links reference the parent module's safety/provenance contract and included docs in `ptr/docs/*.md`.

## Risks

- Provenance handling is subtle. `with_metadata_of` preserves only the provenance of `self`, not `meta`; misuse can create pointers with plausible addresses but invalid provenance.
- Const evaluation differs from runtime for pointer comparison and null checks. `is_null` intentionally panics in const contexts where nullness cannot be proven.
- In-bounds arithmetic APIs have strong immediate UB preconditions, while wrapping APIs delay the issue until dereference. Confusing the two can make unsafe code unsound.
- `offset_from` and unsigned variants require same-allocation derivation and non-ZST pointees; the implementation panics for ZSTs and UB-checks only part of the contract.
- Raw reference conversions (`as_ref`, `as_ref_unchecked`, `as_uninit_ref`, raw slice conversions) can create references only when the pointer is non-null, aligned, dereferenceable, initialized as required, and aliasing rules are satisfied.
- Pointer comparisons ignore provenance but wide-pointer equality can include metadata. Trait-object metadata comparison is not a reliable identity test.
- Alignment APIs operate on data-pointer addresses only for wide pointers and panic for non-power-of-two alignments.

## Test and Build Signals

- The file is part of `core`, so build signals include compiler acceptance of lang/unstable/stable attributes, feature gates, const-stability attributes, and intrinsic availability.
- Many methods have doctest examples embedded in their rustdoc, including null checks, arithmetic, raw slice helpers, alignment, and pointer comparison.
- `ub_checks::assert_unsafe_precondition!` calls provide debug/Miri-oriented validation for address overflow, non-null/alignment, non-overlap, and ordering conditions.
- `#[cfg_attr(miri, track_caller)]` and Miri-specific symbolic alignment support indicate Miri is an important validation consumer.
- Const-stable methods rely on `const_eval_select`, const intrinsics, and explicit const feature attributes; const-eval regressions would show up as build or compiletest failures around these APIs.
