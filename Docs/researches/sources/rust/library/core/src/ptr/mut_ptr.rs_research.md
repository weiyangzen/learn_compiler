# Research: sources/rust/library/core/src/ptr/mut_ptr.rs

## Purpose

This file defines inherent methods and standard trait implementations for the primitive mutable raw pointer type `*mut T`. It is the mutable half of the core raw-pointer API: null checks, casts, strict/exposed provenance address operations, metadata recomposition for wide pointers, reference conversion helpers, pointer arithmetic, memory reads/writes/copies, alignment queries, raw slice and array helpers, and address-based comparison/default behavior.

The implementation is intentionally thin over lower-level `core::ptr` functions and compiler intrinsics. Most methods are API surface, documentation, safety contracts, const/stability annotations, and small wrappers preserving metadata or mutability around the actual primitive operation.

## Important APIs/data structures

- `impl<T: PointeeSized> *mut T` is the main API block for possibly wide mutable raw pointers. It includes `is_null`, `cast`, `try_cast_aligned`, `with_metadata_of`, `cast_const`, `addr`, `expose_provenance`, `with_addr`, `map_addr`, `to_raw_parts`, `as_ref`, `as_ref_unchecked`, `as_uninit_ref`, pointer arithmetic, memory operations, and alignment helpers.
- Provenance/address APIs split strict provenance (`addr`, `with_addr`, `map_addr`) from exposed provenance (`expose_provenance`). `with_metadata_of` uses `from_raw_parts_mut` and `metadata` to combine the data address/provenance of one pointer with metadata from another.
- Reference conversion APIs include nullable forms (`as_ref`, `as_mut`, `as_uninit_ref`, `as_uninit_mut`) and unchecked non-null forms (`as_ref_unchecked`, `as_mut_unchecked`). The nullable forms return `Option` after `is_null`; unchecked forms directly dereference.
- Arithmetic APIs include checked-UB unsafe movement (`offset`, `byte_offset`, `add`, `byte_add`, `sub`, `byte_sub`) and safe-to-create wrapping movement (`wrapping_offset`, `wrapping_byte_offset`, `wrapping_add`, `wrapping_byte_add`, `wrapping_sub`, `wrapping_byte_sub`). Byte variants cast through `u8` and restore metadata.
- Distance APIs include signed `offset_from`, `byte_offset_from` and non-negative `offset_from_unsigned`, `byte_offset_from_unsigned`; they delegate to const-pointer methods and inherit same-allocation, exact-multiple, and non-ZST requirements.
- Memory APIs wrap `read`, `read_volatile`, `read_unaligned`, `copy_to`, `copy_to_nonoverlapping`, `copy_from`, `copy_from_nonoverlapping`, `drop_in_place`, `write`, `write_bytes`, `write_volatile`, `write_unaligned`, `replace`, and `swap`.
- Specialized pointer families add `cast_uninit` for `*mut T`, `cast_init` for `*mut MaybeUninit<T>`, `cast_slice` for thin pointers, `len`, `is_empty`, `as_mut_array`, `split_at_mut`, `split_at_mut_unchecked`, `as_mut_ptr`, `get_unchecked_mut`, `as_uninit_slice`, and `as_uninit_slice_mut` for `*mut [T]`, plus `cast_array` and `*mut [T; N]` buffer/slice helpers.
- Trait impls provide address-based `PartialEq`, `Eq`, `Ord`, `PartialOrd`, and `Default` for thin `*mut T`, where default is `null_mut()`.

## Control flow

Most methods are single-step wrappers. Casts are raw casts or metadata recompositions. Null-aware methods branch on `self.is_null()` and either return `None` or construct references/slices using unsafe dereference or `slice::from_raw_parts(_mut)`.

Unsafe arithmetic methods perform optional runtime UB checks before invoking intrinsics. `offset` uses `const_eval_select` to avoid runtime overflow in `count * size_of::<T>()` and address addition. `add` and `sub` do debug-only UB precondition checks; `sub` special-cases ZSTs because pointer arithmetic over zero-sized pointees does not move. Wrapping arithmetic directly calls `intrinsics::arith_offset` or wraps signed offsets, postponing in-allocation obligations until dereference.

Memory operation methods are pass-throughs to the corresponding `crate::ptr` free functions, keeping method receiver ergonomics while relying on those functions for actual semantics. Slice splitting first checks `mid <= len` in the checked variant, then obtains the base element pointer, computes the tail with `add(mid)`, and constructs two raw slices with adjusted lengths.

Comparison impls use primitive pointer comparisons and map them to `Ordering`; diagnostics warn that pointer comparisons are unreliable in const evaluation.

## Dependencies

- Imports `super::*`, which supplies pointer constructors, metadata helpers, raw memory free functions, `MaybeUninit`, and pointer traits from the enclosing `ptr` module.
- Uses `crate::intrinsics` and `const_eval_select` for pointer arithmetic, pointer masking, and const-vs-runtime UB checks.
- Uses `crate::mem::{self, SizedTypeProperties}` for pointer-to-integer transmute and ZST detection.
- Uses `crate::marker::{Destruct, PointeeSized}` to express pointee sizing and const drop requirements.
- Uses `crate::slice::{self, SliceIndex}` for raw slice construction and unchecked indexing.
- Uses `ub_checks::assert_unsafe_precondition!` without importing it directly through `super::*`.
- Uses `crate::cmp::Ordering::{Equal, Greater, Less}` for pointer ordering output.

## Integration points

- Exposes stable and unstable primitive pointer methods consumed throughout `core`, `alloc`, `std`, and user unsafe code.
- Mirrors many `*const T` methods while preserving mutability or returning mutable references/slices where applicable.
- Integrates with pointer provenance model documentation and APIs shared by `core::ptr`, especially `from_raw_parts_mut`, `metadata`, `without_provenance_mut`, and exposed-provenance functions.
- Provides receiver-method forms of `crate::ptr` free functions, so changes must stay semantically aligned with `read`, `write`, `copy`, `drop_in_place`, `replace`, and `swap`.
- Raw slice methods connect pointer APIs to `slice::from_raw_parts_mut`, `SliceIndex`, and future raw-slice ergonomics such as `raw_slice_split`, `slice_ptr_get`, and `ptr_as_uninit`.
- Trait impls define comparison/default behavior for the primitive type and affect generic code relying on pointer ordering or `Default`.

## Risks

- Unsoundness risk is concentrated in safety contracts: same-allocation arithmetic, provenance preservation, null/non-null reference conversion, alignment, aliasing for `&mut`, and initialization state for `MaybeUninit`.
- `with_metadata_of` can easily be misused by combining an address/provenance from one allocation with metadata from another; the implementation deliberately does not merge provenance.
- `addr` relies on a sysroot-specific pointer-to-integer transmute semantic rather than a general stable transmute guarantee.
- Const-eval behavior differs for pointer comparisons and null checks; several methods document panics or indeterminate comparisons during const evaluation.
- Wide pointer comparisons are explicitly allowed with `allow(ambiguous_wide_pointer_comparisons)`, so metadata-sensitive equality or ordering changes could be surprising.
- Raw slice APIs can produce raw slices with null or invalid data pointers safely, but any conversion to references must still satisfy stricter slice invariants.
- Adding wrapping methods to non-null wrappers is avoided elsewhere because wrapping could produce null; here raw pointers can represent null, so callers must validate before reference conversion.

## Test/build signals

- The file is dense with rustdoc examples, `compile_fail`, `should_panic`, and feature-gated examples that act as documentation tests for stable and unstable APIs.
- Stability and const-stability attributes are significant build signals: changing signatures, constness, feature gates, or diagnostic item names can break compiler/library tests.
- Miri-specific `track_caller` and symbolic-alignment hooks indicate expected validation by Miri and const-eval tests around UB reporting and alignment reasoning.
- Debug-only UB checks for `add`/`sub` and unconditional checks for `offset` imply tests should cover debug assertions, const-eval paths, and release behavior separately.
- Pointer trait impl diagnostics reference const-eval issue behavior; compile tests likely assert exact diagnostics for pointer comparisons in const contexts.
