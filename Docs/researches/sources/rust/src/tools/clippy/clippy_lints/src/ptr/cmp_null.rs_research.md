# Research: sources/rust/src/tools/clippy/clippy_lints/src/ptr/cmp_null.rs

## Purpose
Suggests `.is_null()` instead of comparing a raw pointer against `ptr::null()` or `ptr::null_mut()`.

## Important APIs/Data Structures
`check` returns `bool` to tell the parent pointer pass whether it emitted a null-comparison lint. `is_null_path` recognizes zero-argument calls resolving to diagnostic names `ptr_null` or `ptr_null_mut`.

## Control Flow
The checker examines equality/inequality operands supplied by `ptr/mod.rs`. If the lint is allowed at the expression and exactly one side is a null constructor, it builds a suggestion on the non-null side, prefixing `!` for `!=`, emits `CMP_NULL`, and returns `true`.

## Dependencies
Uses `is_lint_allowed`, `MaybeResPath`/diagnostic names, `Sugg`, rustc HIR expressions, and `span_lint_and_sugg`.

## Integration Points
Called first from `Ptr::check_expr`; if it returns `false`, `ptr_eq::check` may inspect the same comparison.

## Risks
Only direct `ptr::null()` and `ptr::null_mut()` calls are recognized. The function deliberately respects per-node lint allowances before preventing `ptr_eq` fallback.

## Test/Build Signals
Tests should cover `== null`, `!= null_mut`, reversed operands, lint allowances, non-null functions, and interaction with `PTR_EQ`.
