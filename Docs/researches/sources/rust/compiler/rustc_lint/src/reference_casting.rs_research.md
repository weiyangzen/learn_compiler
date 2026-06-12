# Research: sources/rust/compiler/rustc_lint/src/reference_casting.rs

## Purpose

This file implements the `invalid_reference_casting` late lint. It detects undefined behavior patterns where a shared reference is cast through raw pointers to a mutable reference or assignment target, and where a reference is cast to a raw pointer for a larger memory layout than the backing allocation can support.

## Important APIs and Data Structures

`InvalidReferenceCasting` implements `LateLintPass::check_expr`. `PatternKind` classifies the use site as `Borrow { mutbl }` or `Assign`. `borrow_or_assign` recognizes `&mut *ptr`, `&*ptr`, direct assignment through `*ptr`, compound assignment through `*ptr`, and calls to `ptr::write`, `ptr::write_volatile`, or `ptr::write_unaligned`.

`is_cast_from_ref_to_mut_ptr` checks whether a cast chain starts from `&T` and ends at `*mut T`, using `peel_casts`. `is_cast_to_bigger_memory_layout` compares layouts of the source reference type, target pointer type, and backing allocation. Diagnostics are `InvalidReferenceCastingDiag` variants.

## Control Flow

`check_expr` first asks `borrow_or_assign` whether the expression is a borrow or write through a dereferenced raw pointer. It normalizes the origin with `cx.expr_or_init` and caches `peel_casts` results. For mutable borrows or assignments, it calls `is_cast_from_ref_to_mut_ptr` and emits either `BorrowAsMut` or `AssignToRef`. Independently, it calls `is_cast_to_bigger_memory_layout` and emits `BiggerLayout` when the target layout exceeds both the referenced layout and the backing allocation layout.

## Dependencies

The lint depends on HIR expression patterns, typeck node types, raw pointer and reference type kinds, `Ty::is_freeze`, concrete skeleton detection, layout queries through `LayoutOf`, and the shared `peel_casts` helper. It also relies on diagnostic item names for pointer write functions.

## Integration Points

This deny-by-default lint integrates with unsafe-code diagnostics and Rust's aliasing model. It uses type layout and interior mutability knowledge to distinguish legal `UnsafeCell`-based patterns from invalid casts, although generic or non-concrete cases are treated conservatively.

## Risks

The lint looks for specific syntactic use sites, so UB patterns can be missed if they are expressed through helper functions or more complex pointer flows. Layout detection intentionally skips index, field, and reborrow allocation origins to avoid false positives. Interior mutability handling is conservative around generic skeleton types and `UnsafeCell` methods.

## Test and Build Signals

Tests should cover `*(r as *const T as *mut T) = ...`, `&mut *(...)`, pointer write APIs, interior mutability via `UnsafeCell`, generic types, larger-layout casts, and skipped field/index/reborrow cases. Build signals include changes to HIR assignment forms, layout query APIs, and cast-peeling behavior.
