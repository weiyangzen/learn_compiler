# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/ptr_cast_constness.rs

## Purpose
This file implements `PTR_CAST_CONSTNESS`, suggesting safer APIs for raw pointer casts that only change constness.

## Important APIs/data structures
It exposes `check` for `as` casts and `check_null_ptr_cast_method` for `.cast_mut()`/`.cast_const()` on null pointer constructors. It uses raw pointer type equality, mutability comparison, diagnostic item names for `ptr::null` and `ptr::null_mut`, and MSRV gates.

## Control flow
The explicit check requires raw source and target pointers with identical pointee type but different mutability and no erased regions. Null-pointer casts are rewritten directly to `null_mut::<T>()` or `null::<T>()`. Otherwise, when MSRV permits pointer constness methods, it suggests `.cast_mut()` or `.cast_const()`, with special handling for nested casts to inferred pointers so method resolution still works.

## Dependencies
The file depends on rustc raw pointer types, HIR calls and paths, type visitation, `std_or_core`, snippets, MSRV constants, and diagnostics.

## Integration points
`casts/mod.rs` calls `check` inside explicit casts and `check_null_ptr_cast_method` for all expressions so method-based null constness changes are also simplified.

## Risks
Region-erased types and inferred nested pointer casts can make suggestions invalid. Null pointer source reconstruction depends on turbofish source text. Applicability is machine-applicable only after these checks pass.

## Test/build signals
Tests should cover `*const T` to `*mut T`, reverse casts, different pointee types, null/null_mut casts, `.cast_mut()` on null, nested inferred casts, and MSRV gating.
