# Research: sources/rust-clippy/clippy_lints/src/casts/ptr_as_ptr.rs

## Purpose

`ptr_as_ptr.rs` implements `PTR_AS_PTR`, preferring raw pointer `.cast::<T>()` over `as` casts that preserve pointer constness.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_from_expr, cast_from, cast_to_hir, cast_to, msrv)`. Internal `OmitFollowedCastReason` handles `ptr::null` and `ptr::null_mut`, and `qpath_span_without_turbofish` trims existing turbofish spans.

## Control Flow

`check` requires raw pointer source and target types with equal mutability, a sized target pointee, and `POINTER_CAST` MSRV. It builds an optional turbofish from the target pointee type unless `_` was used. Null pointer constructors are rewritten directly to `null::<T>()` or `null_mut::<T>()`; other casts become `ptr_expr.cast::<T>()`.

## Dependencies

Dependencies include Clippy diagnostics, proc-macro guards, MSRV helpers, source snippets, `Sugg`, rustc HIR expressions, qpaths and type syntax, type APIs, spans, and symbols.

## Integration Points

The casts dispatcher calls this for explicit casts before underscore and borrow-as-pointer checks. It covers only raw-pointer casts that do not change constness; `ptr_cast_constness` handles constness changes.

## Risks

Risks include target pointee unsizedness, inference failure for null constructors, and macro/proc-macro spans. The implementation omits the `.cast()` call for null constructors to avoid type inference problems.

## Test/Build Signals

Build signals are successful MSRV and type-sizedness checks. Tests should cover const-to-const and mut-to-mut casts, constness-changing exclusions, inferred target pointees, null and null_mut constructors, unsized targets, proc macros, and turbofish formatting.
