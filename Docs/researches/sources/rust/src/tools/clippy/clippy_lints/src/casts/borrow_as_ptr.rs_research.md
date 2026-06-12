# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/borrow_as_ptr.rs

## Purpose
This file implements `BORROW_AS_PTR`, suggesting raw reference syntax or pointer macros instead of borrowing only to cast to a raw pointer.

## Important APIs/data structures
It exposes `check` for explicit `&expr as *const/*mut T` casts and `check_implicit_cast` for compiler-inserted reference-to-raw-pointer coercions. It uses MSRV gates for raw reference syntax, source snippets, parent expression lookup, and adjustment analysis.

## Control flow
The explicit check requires a raw pointer target, a borrow operand, no trait-object pointee, no lint allow at the expression, no temporary pointee, and no proc-macro origin. Depending on MSRV, it suggests `&raw const/mut expr` or `core/std::ptr::addr_of(_mut)!(expr)`. The implicit check detects HIR adjustments from reference to raw pointer outside an explicit cast and replaces the borrow prefix with `&raw` syntax.

## Dependencies
The file depends on rustc HIR borrow and type syntax, type adjustments, Clippy MSRV constants, snippet helpers, proc-macro detection, temporary-value analysis, and `std_or_core` selection.

## Integration points
`casts/mod.rs` calls `check` for explicit casts and `check_implicit_cast` for every expression once `RAW_REF_OP` is available. If this lint emits for an explicit cast, `ref_as_ptr` is skipped to avoid duplicate suggestions.

## Risks
Taking raw pointers to temporaries can create dangling pointers, so those are suppressed. Parentheses and macro context can break suggestions; the code trims enclosing parentheses and avoids proc macros. MSRV controls which replacement syntax is valid.

## Test/build signals
Tests should cover const and mut borrows, temporaries, external/proc macros, parenthesized casts, MSRV fallback to `addr_of!`, implicit coercions, and interaction with `REF_AS_PTR`.
