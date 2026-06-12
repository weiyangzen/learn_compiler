# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/fn_to_numeric_cast_with_truncation.rs

## Purpose
This file implements `FN_TO_NUMERIC_CAST_WITH_TRUNCATION`, warning when a function pointer is cast to an integer type too small to hold an address.

## Important APIs/data structures
`check(cx, expr, cast_expr, cast_from, cast_to)` uses `utils::int_ty_to_nbits`, source `Ty::is_fn`, target data-layout pointer size, and snippets.

## Control flow
The checker requires an integer target and function source. If the target bit width is less than the platform pointer size, it emits a diagnostic explaining the truncation and suggests casting to `usize` first.

## Dependencies
It depends on rustc type predicates and data layout, shared cast utilities, snippet helpers, and diagnostics.

## Integration points
`casts/mod.rs` calls it in the numeric-target branch with the other function-pointer cast lints.

## Risks
The exact truncation risk is target-dependent. The suggested `usize` cast is a portability-oriented intermediate and may not match intentional address truncation, so applicability is maybe-incorrect.

## Test/build signals
Tests should cover small integer targets, pointer-width targets, larger targets handled by the non-truncation lint, and target architecture differences.
