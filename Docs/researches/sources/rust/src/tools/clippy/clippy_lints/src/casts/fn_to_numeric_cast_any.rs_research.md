# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/fn_to_numeric_cast_any.rs

## Purpose
This file implements `FN_TO_NUMERIC_CAST_ANY`, a restriction lint that flags any cast from a function pointer/function item to a numeric type.

## Important APIs/data structures
`check(cx, expr, cast_expr, cast_from, cast_to)` only needs `Ty::is_fn`, the target type for message text, and source snippets for suggestions.

## Control flow
If the cast source type is a function, the lint emits a diagnostic and a verbose suggestion showing what the code would look like if the function were invoked before casting its return value.

## Dependencies
It depends on rustc type predicates, HIR expression spans, Clippy snippet helpers, and diagnostics.

## Integration points
`casts/mod.rs` calls this for numeric target casts alongside the more specific function-pointer portability lints. Because this lint is restriction-level, users opt into the broader policy.

## Risks
The suggested `fn() as T` form is only a guess at likely intent and may be wrong for functions with parameters or code that intentionally stores addresses, so applicability is maybe-incorrect.

## Test/build signals
Tests should cover zero-argument functions, functions with parameters, closures or function pointers as distinct cases, and interaction with the narrower function-pointer lints.
