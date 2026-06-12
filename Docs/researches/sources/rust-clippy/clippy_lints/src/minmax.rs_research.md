# Research: sources/rust-clippy/clippy_lints/src/minmax.rs

## Purpose
Implements the `MIN_MAX` correctness lint for swapped `min`/`max` clamp patterns that always produce a constant result, such as `min(0, max(100, x))` or method-chain equivalents.

## Important APIs/Data Structures
`MinMaxPass` is the late lint pass. `MinMax` is a small enum distinguishing `Min` and `Max`. `min_max` recognizes function and method forms, and `fetch_const` extracts the one constant argument plus the non-constant expression.

## Control Flow
`check_expr` first recognizes an outer min/max expression and then tries to recognize the remaining non-constant operand as an inner min/max expression. It requires opposite operators and compares the outer and inner constants using `Constant::partial_cmp`. If the ordering proves the outer operation clamps the whole expression to its constant, the lint reports the full expression span.

## Dependencies
The lint uses `clippy_utils::consts::ConstEvalCtxt`, diagnostic names `cmp_min` and `cmp_max`, `MaybeDef`/`MaybeTypeckRes` helpers, type checking for method resolution, and rustc constant comparison.

## Integration Points
It is registered by `declare_lint_pass!(MinMaxPass => [MIN_MAX])`. It handles both free functions resolved to `std::cmp::{min,max}` and method calls on floats or `Ord`-based types.

## Risks
Only local constant evaluation is considered, and exactly one constant argument must be present at each layer. Partial ordering can fail for values such as NaN. Method recognition is tied to diagnostic names and `Ord` parent detection, so rustc or library changes could alter coverage.

## Test/Build Signals
Tests should cover free-function and method forms, equal boundaries, reversed min/max pairs, float behavior, non-constant operands, and cases where ordering is not available. Build signals mainly come from `Constant` and diagnostic-name API compatibility.
