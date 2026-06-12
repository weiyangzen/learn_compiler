# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/powi.rs

## Purpose
Detects `x.powi(2) + y` or `x.powi(2) - y` patterns and suggests `x.mul_add(x, y)` under `SUBOPTIMAL_FLOPS`.

## Important APIs/Data Structures
The file exposes `pub(super) fn check`, using constant evaluation to recognize exponent `2` and `get_parent_expr` to inspect surrounding arithmetic.

## Control Flow
After confirming the exponent is integer two, the code checks the parent expression. It first suppresses cases that are part of a hypotenuse candidate under a surrounding `.sqrt()`. For addition/subtraction parents, it selects the other addend, accounts for subtraction when the powi call is on the right, and emits a `mul_add` suggestion.

## Dependencies
Uses `ConstEvalCtxt`, `Sugg`, `get_parent_expr`, `sym::sqrt`, shared `hypot::detect`, HIR method/binary expressions, and `SUBOPTIMAL_FLOPS`.

## Integration Points
Called by the dispatcher for floating-point `.powi(...)` calls in std contexts.

## Risks
Only exponent two is handled. The suggestion uses fused multiply-add semantics, which may change rounding compared with separate operations.

## Test/Build Signals
Tests should include `powi(2)` on either side of `+`/`-`, non-two exponents, nested sqrt hypot suppression, negative addend handling, and receiver snippets requiring parentheses.
