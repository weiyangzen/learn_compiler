# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/ref_as_ptr.rs

## Purpose
This file implements `REF_AS_PTR`, suggesting `ptr::from_ref` or `ptr::from_mut` instead of casting a reference to a raw pointer with `as`.

## Important APIs/data structures
`check(cx, expr, cast_expr, cast_to_hir_ty)` resolves the source and target types, determines target mutability, and constructs an optional turbofish from the HIR target type.

## Control flow
The check requires the cast source type to be a reference, the target type to be a raw pointer, and access to `std` or `core`. It suppresses let/const/static cases where taking a pointer to a temporary would change behavior. It then chooses `from_ref` or `from_mut`, preserves explicit pointee type when present, and suggests replacing the whole cast.

## Dependencies
It depends on rustc typeck results, HIR target pointer syntax, Clippy expression-use-site analysis, temporary-value detection, `std_or_core`, `Sugg`, and diagnostics.

## Integration points
`casts/mod.rs` calls this only if `borrow_as_ptr` did not already emit for the same explicit cast and the MSRV supports `ptr::from_ref`.

## Risks
Temporaries and use-site context can affect lifetimes and pointer validity, so the file suppresses some binding contexts. It must also avoid duplicate suggestions with `BORROW_AS_PTR`.

## Test/build signals
Tests should include shared and mutable references, explicit and inferred pointee targets, temporaries assigned to bindings, no-std paths, and interaction with `borrow_as_ptr`.
