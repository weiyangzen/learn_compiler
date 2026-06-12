# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/ptr_as_ptr.rs

## Purpose
This file implements `PTR_AS_PTR`, suggesting pointer `.cast::<T>()` instead of `as` casts between raw pointers that keep the same constness.

## Important APIs/data structures
`OmitFollowedCastReason` tracks null-pointer constructors where the suggestion should call `null::<T>()` or `null_mut::<T>()` directly. `check` uses raw pointer type matching, MSRV gating, pointee sizedness, and HIR target syntax.

## Control flow
The checker requires raw source and target pointers with equal mutability, a sized target pointee, pointer-cast MSRV support, and no proc-macro origin. It builds a turbofish from the HIR target type, with special handling for `std/core::ptr::null` and `null_mut` because a following `.cast()` may not infer correctly. Otherwise it suggests `expr.cast::<T>()`.

## Dependencies
It depends on rustc raw pointer types, HIR pointer target syntax, source snippets, proc-macro detection, MSRV constants, `Sugg`, and diagnostics.

## Integration points
`casts/mod.rs` calls this for explicit casts after constness-changing pointer casts are considered, covering only same-constness pointer-to-pointer conversions.

## Risks
Pointer `.cast` requires sized target pointee, so unsized targets must be skipped. Null pointer constructors need special inference handling. Proc-macro output is avoided to prevent bad suggestions.

## Test/build signals
Tests should cover const and mut raw pointers, null/null_mut casts, inferred target types, unsized pointees, proc macros, MSRV gating, and unchanged versus changed constness.
