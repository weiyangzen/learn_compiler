# Research: sources/rust-clippy/clippy_lints/src/ptr/cmp_null.rs

## Purpose
Suggests `.is_null()` instead of comparing raw pointers to `ptr::null()` or `ptr::null_mut()`.

## Important APIs/Data Structures
`check` returns `true` when it emits `CMP_NULL`, allowing the parent pointer pass to skip `ptr_eq`. `is_null_path` recognizes null constructors.

## Control Flow
The function ignores the lint if it is allowed at the expression. It identifies which side is a null call, builds a suggestion from the non-null side, and prefixes `!` for inequality.

## Dependencies
Uses `is_lint_allowed`, `MaybeDef`, `MaybeResPath`, `Sugg`, pointer null diagnostic names, and `span_lint_and_sugg`.

## Integration Points
Called first from `ptr/mod.rs::check_expr` for equality/inequality binary expressions.

## Risks
Only zero-argument `ptr::null` and `ptr::null_mut` calls are recognized. It depends on diagnostic names for resolution.

## Test/Build Signals
Tests should cover equality, inequality, reversed operands, allowed lint suppression, non-null functions, and suggestion parentheses.
