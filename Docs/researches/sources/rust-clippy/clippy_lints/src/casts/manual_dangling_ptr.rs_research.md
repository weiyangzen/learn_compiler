# Research: sources/rust-clippy/clippy_lints/src/casts/manual_dangling_ptr.rs

## Purpose

`manual_dangling_ptr.rs` implements `MANUAL_DANGLING_PTR`, detecting integer-to-pointer casts that manually create dangling but aligned sentinel pointers.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, cast_to_hir)`. Helpers include `is_expr_const_aligned`, `is_align_of_call`, and `is_literal_aligned`, which compare integer constants or `align_of::<T>()` calls to the target pointee alignment.

## Control Flow

`check` recognizes casts from aligned nonzero integer expressions to raw pointers and suggests using the standard dangling pointer constructor when the MSRV gate in the parent pass allows it. Alignment helpers validate either `align_of::<Target>()` or literal values that fit the target layout alignment.

## Dependencies

Dependencies include Clippy diagnostics and suggestions, rustc HIR expressions, generic args, literals, type syntax, layout queries, symbols, and the parent lint constant.

## Integration Points

The casts dispatcher calls this only when the configured MSRV meets `MANUAL_DANGLING_PTR`, so suggestions rely on the modern library API being available.

## Risks

Risks include recognizing only simple constant alignment forms and layout-query failures. The lint must avoid suggesting dangling pointers for null or insufficiently aligned values.

## Test/Build Signals

Build signals are successful use of layout and generic-argument APIs. Tests should cover literal aligned values, zero, unaligned values, `align_of::<T>()`, mismatched align types, const expressions, mutable and const raw pointers, and MSRV gating.
