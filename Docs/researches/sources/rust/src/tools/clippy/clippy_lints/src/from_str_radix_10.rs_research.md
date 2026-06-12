# Research: sources/rust/src/tools/clippy/clippy_lints/src/from_str_radix_10.rs

## Purpose
Implements `FROM_STR_RADIX_10`, suggesting `str::parse::<int>()` instead of primitive integer `from_str_radix(..., 10)`.

## Important APIs/Data Structures
`FromStrRadix10` is a `LateLintPass`. `is_ty_stringish` recognizes `String` and `&str`-like types to simplify borrowed source expressions.

## Control Flow
`check_expr` matches type-relative calls where the method is `from_str_radix`, the radix argument is integer literal `10`, and the type path resolves to a primitive signed or unsigned integer. Const contexts are skipped because `parse` is not const. If the source is a borrow of a string-like expression, it suggests parsing the inner expression; otherwise it suggests parsing the source.

## Dependencies
Uses Clippy integer literal detection, `Sugg`, const-context detection, HIR type paths, primitive type resolution, and rustc type inspection.

## Integration Points
Runs as a late expression lint and emits a `MaybeIncorrect` suggestion with turbofish type.

## Risks
Known issue: borrowed complex expressions may produce correct but unnecessarily complex suggestions. Const contexts are intentionally suppressed.

## Test/Build Signals
Tests should cover signed/unsigned primitives, radix 10 only, non-10 radices, borrowed strings, non-string sources, const contexts, type aliases/nonprimitive paths, and suggestion parseability.
