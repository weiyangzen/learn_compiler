# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/fn_to_numeric_cast.rs

## Purpose
This file implements `FN_TO_NUMERIC_CAST`, warning when a function pointer is cast to a numeric type other than `usize` even though the target is wide enough.

## Important APIs/data structures
`check(cx, expr, cast_expr, cast_from, cast_to)` uses `utils::int_ty_to_nbits`, `Ty::is_fn`, pointer-size data layout, and snippet helpers.

## Control flow
The function first requires an integer target. If the source is a function item and the target width is at least the platform pointer size but the target is not `usize`, it suggests casting to `usize` instead.

## Dependencies
It depends on rustc type predicates, target data layout through `TyCtxt`, shared cast utilities, snippets, and diagnostics.

## Integration points
`casts/mod.rs` calls it in the numeric-target branch after the more general `FN_TO_NUMERIC_CAST_ANY` restriction lint.

## Risks
The lint is portability-oriented and does not know user intent. It leaves truncating targets to `fn_to_numeric_cast_with_truncation` and does not warn for `usize`.

## Test/build signals
Tests should include casts to `usize`, `isize`, wider integers, pointer-width integers, non-function values, and architecture-sensitive pointer size behavior.
