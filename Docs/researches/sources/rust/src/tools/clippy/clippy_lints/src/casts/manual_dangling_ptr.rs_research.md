# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/manual_dangling_ptr.rs

## Purpose
This file implements `MANUAL_DANGLING_PTR`, detecting small aligned integer constants or `align_of::<T>()` calls cast to raw pointers to create dangling sentinel pointers.

## Important APIs/data structures
`check(cx, expr, from, to)` inspects target HIR pointer types. `is_expr_const_aligned`, `is_align_of_call`, and `is_literal_aligned` decide whether the source expression represents an aligned non-zero dangling address.

## Control flow
The check is MSRV-gated in `casts/mod.rs`. It requires a raw pointer target, an initializer-like source that is either matching `align_of::<T>()` or a positive integer not exceeding target alignment, access to `std` or `core`, and a sized pointee. It suggests `ptr::dangling::<T>()` or `ptr::dangling_mut::<T>()`, omitting the turbofish when the pointee type is inferred.

## Dependencies
It depends on rustc HIR literals, generic args, path resolution, layout queries, Clippy expression initializer peeling, `std_or_core`, and diagnostics.

## Integration points
`casts/mod.rs` calls it only when the configured MSRV supports dangling pointer constructors.

## Risks
The lint intentionally treats only small aligned constants as manual dangling pointers, avoiding `0` and arbitrary addresses. Layout-query failures, unsized pointees, or missing source text suppress suggestions.

## Test/build signals
Tests should cover integer literals, zero, `align_of::<T>()`, mismatched generic types, mutable and const pointers, inferred pointee types, no-std, unsized pointees, and MSRV gating.
