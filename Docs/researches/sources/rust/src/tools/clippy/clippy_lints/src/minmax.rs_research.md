# Research: sources/rust/src/tools/clippy/clippy_lints/src/minmax.rs

## Purpose
Implements `MIN_MAX`, a correctness lint for swapped `min`/`max` clamp patterns that always evaluate to a constant, such as `min(0, max(100, x))`.

## Important APIs/Data Structures
`MinMax` identifies whether an expression is a min or max call. `min_max` recognizes free functions and method calls. `fetch_const` extracts the constant bound and the non-constant expression using `ConstEvalCtxt` and `Constant`.

## Control Flow
`check_expr` first recognizes an outer min/max with exactly one constant argument, then recognizes a nested min/max in the non-constant argument. If the operations are opposite and the outer constant ordering makes the final result fixed, it emits the lint.

## Dependencies
Uses Clippy constant evaluation, diagnostic names `cmp_min` and `cmp_max`, `MaybeDef`/`MaybeTypeckRes`, HIR expression matching, type checking, and `Constant::partial_cmp`.

## Integration Points
Registered with `declare_lint_pass!(MinMaxPass => [MIN_MAX])` and runs as a late expression lint after type information is available.

## Risks
The lint depends on constant evaluation and partial ordering; floats and non-`Ord` method calls need care. It intentionally requires one constant and one non-constant argument, so complex but equivalent forms are ignored.

## Test/Build Signals
Useful tests cover free-function and method forms, equality of bounds, reversed argument order, floats, `Ord` methods, non-constant arguments, and valid clamp ordering that should not lint.
