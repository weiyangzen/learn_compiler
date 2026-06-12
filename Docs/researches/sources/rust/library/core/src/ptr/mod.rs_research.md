# Research: sources/rust/library/core/src/ptr/mod.rs

## Purpose

This file is the root of `core::ptr`, the module for manual memory management through raw pointers. It provides the public safety/provenance documentation for raw pointer operations, declares and re-exports pointer submodules, and implements the stable free-function API for copying, moving, reading, writing, dropping, constructing, comparing, hashing, and forming raw pointers.

It is both documentation anchor and implementation hub. The top-level docs define validity, alignment, pointer-to-reference conversion, allocation, strict provenance, and exposed provenance. The code then implements those concepts through raw-pointer functions, compiler intrinsics, UB precondition checks, and raw-reference macros.

## Important APIs and Data Structures

- Module re-exports:
  - `metadata::{DynMetadata, Pointee, Thin, from_raw_parts, from_raw_parts_mut, metadata}`.
  - `NonNull` from `non_null`.
  - `Unique` from `unique`.
  - Deprecated `Alignment = mem::Alignment`.
- Memory copy/fill/drop APIs:
  - `copy_nonoverlapping`, `copy`, `write_bytes`.
  - `drop_in_place` and compiler lang-item helper `drop_glue`.
- Pointer construction APIs:
  - `null`, `null_mut`.
  - `without_provenance`, `without_provenance_mut`.
  - `dangling`, `dangling_mut`.
  - `with_exposed_provenance`, `with_exposed_provenance_mut`.
  - `from_ref`, `from_mut`.
  - `slice_from_raw_parts`, `slice_from_raw_parts_mut`.
- Memory manipulation APIs:
  - `swap`, `swap_nonoverlapping`, `replace`.
  - Helpers `swap_nonoverlapping_const`, `swap_chunk`, and `swap_nonoverlapping_bytes`.
- Typed and untyped access APIs:
  - `read`, `read_unaligned`.
  - `write`, `write_unaligned`.
  - `read_volatile`, `write_volatile`.
- Alignment helper:
  - `pub(crate) unsafe fn align_offset<T>(p, a)`.
- Comparison and hashing:
  - `eq`, `addr_eq`, `fn_addr_eq`, `hash`.
  - Trait impls for function pointers: `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `fmt::Pointer`, and `fmt::Debug`.
- Raw-reference macros:
  - `addr_of!` and `addr_of_mut!`, both soft-deprecated in favor of `&raw const` and `&raw mut`.

## Control Flow

The module-level functions mostly enforce or document safety preconditions, then delegate to intrinsics or smaller helpers.

- `copy_nonoverlapping`, `copy`, and `write_bytes` use `ub_checks::assert_unsafe_precondition!` for alignment, non-null, and non-overlap where applicable, then call `crate::intrinsics::copy_nonoverlapping`, `copy`, or `write_bytes`.
- `drop_in_place` converts the raw pointer to `&mut T` and calls `drop_glue`, a lang item replaced by compiler-generated drop glue.
- `null` and `null_mut` build thin null pointers through `from_raw_parts`/`from_raw_parts_mut` and no-provenance address zero.
- `without_provenance_mut` transmutes a `usize` into a pointer with no provenance; `without_provenance` delegates to the mutable form. `dangling` and `dangling_mut` delegate to `NonNull::dangling`.
- Exposed-provenance constructors use direct `addr as *const T` or `addr as *mut T` casts.
- `from_ref` and `from_mut` rely on implicit coercion from references to raw pointers.
- Raw slice constructors combine a data pointer with length metadata via metadata constructors.
- `swap` uses stack `MaybeUninit` scratch storage plus copy operations, allowing overlap between the two values.
- `swap_nonoverlapping` first validates non-overlap and alignment. It then uses `const_eval_select`: const evaluation performs an element loop, while runtime computes total byte length with `size_of_val_raw` and swaps pointer-sized chunks plus a short tail.
- `replace` checks pointer alignment/non-null for non-ZSTs, returns `src` directly for ZSTs, and otherwise calls `mem::replace(&mut *dst, src)`.
- `read` uses `intrinsics::read_via_copy` to preserve typed-load optimization metadata; `write` uses `intrinsics::write_via_move` to keep MIR/codegen compact.
- Unaligned read/write use byte-level `copy_nonoverlapping` through `MaybeUninit` or from `src`, avoiding unaligned typed references.
- Volatile read/write check alignment and call `intrinsics::volatile_load` or `volatile_store`.
- `align_offset` implements a power-of-two alignment solver with special cases for ZSTs and stride/alignment divisibility, and a general modular-inverse path for harder strides.
- `eq`, `addr_eq`, `fn_addr_eq`, and `hash` are thin wrappers around raw pointer comparison/address/hash behavior.
- `addr_of!` and `addr_of_mut!` expand directly to `&raw const` and `&raw mut`.

## Dependencies

- Internal submodules: `metadata`, `non_null`, `unique`, `const_ptr`, and `mut_ptr`.
- `crate::intrinsics` provides copy, volatile, read/write, arithmetic, alignment, overflow, exact division, and const-eval support.
- `crate::ub_checks` enforces unsafe preconditions in checking configurations.
- `crate::mem::{self, MaybeUninit, SizedTypeProperties}` supports raw memory operations, ZST branches, transmute, and uninitialized scratch storage.
- `crate::marker::{Destruct, FnPtr, PointeeSized}` supplies compiler-facing bounds for drop glue, function pointers, and raw pointer pointees.
- `crate::num::NonZero` is used to skip zero-byte runtime swaps.
- `crate::{fmt, hash}` supplies pointer formatting and hashing impls.
- `crate::slice_from_raw_parts_mut` style constructors are built from the metadata APIs in `metadata.rs`.

## Integration Points

- `const_ptr.rs` and `mut_ptr.rs` add inherent methods to raw pointer primitive types and delegate many operations to these free functions.
- `metadata.rs` is re-exported here, making pointer metadata APIs part of `core::ptr`.
- `NonNull` and `Unique` are exposed from their submodules and used by collection/runtime internals.
- The module documentation is the authoritative anchor for links from raw pointer methods, volatile operations, provenance APIs, and macro safety docs.
- Compiler integration is deep: lang item `drop_glue`, rustc diagnostic items, stability attributes, const-stability attributes, feature gates, rustdoc aliases, and macro transparency all matter.
- The implementation participates in optimization contracts. Several functions choose intrinsics instead of equivalent Rust code because MIR/LLVM metadata and noalias behavior are important.

## Risks

- The safety contract is broad and easy to violate: validity is operation-specific, null is generally invalid for references/accesses, alignment is usually required even for zero-sized accesses, and aliasing rules still matter.
- Provenance APIs encode unsettled memory-model details. Strict provenance APIs are more precise; exposed provenance intentionally keeps integer-to-pointer behavior ambiguous.
- `without_provenance_mut` and `addr` rely on sysroot-special transmute semantics that are explicitly not general stable transmute guarantees.
- Copy/read/write operations preserve or create bitwise values without respecting ownership. Misuse with non-`Copy` types can double-drop, leak, or use freed data.
- `drop_in_place` safety depends on value validity for dropping and exclusive access during destructor execution.
- Volatile operations are not atomic and do not provide inter-thread synchronization. Their out-of-allocation mode is only for hardware-defined memory effects that do not affect Rust allocations.
- `swap_nonoverlapping` has separate const and runtime paths, optimized byte chunking, and relies on non-overlap; mistakes can corrupt memory or drop padding assumptions.
- `align_offset` is intentionally complex and marked as needing to never panic; changes to constants or unchecked arithmetic could introduce UB or optimizer regressions.
- Raw-reference macros avoid intermediate references only for direct place expressions; `Deref` and `Index` coercions can still create references.

## Test and Build Signals

- Rustdoc examples cover copying, swapping, reads/writes, unaligned access, volatile access, pointer construction, raw slices, comparisons, hashing, and raw-reference macros.
- `ub_checks::assert_unsafe_precondition!` provides debug/checking-mode validation for many language and library UB contracts.
- Miri hooks such as `#[cfg_attr(miri, track_caller)]` signal that diagnostics/backtraces in unsafe pointer misuse are expected test surfaces.
- Const APIs rely on `const_eval_select`, const intrinsics, and `#[rustc_const_stable]` or `#[rustc_const_unstable]` annotations; compiletests should cover both const and runtime behavior.
- Codegen-sensitive comments around `read`, `write`, `swap_nonoverlapping`, and `swap_chunk` are build signals for MIR/LLVM output and performance-sensitive tests.
- Lang items, diagnostic items, feature gates, and stability attributes must remain synchronized with compiler expectations for successful bootstrap and library tests.
