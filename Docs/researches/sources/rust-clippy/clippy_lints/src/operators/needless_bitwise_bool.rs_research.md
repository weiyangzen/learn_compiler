# Research: sources/rust-clippy/clippy_lints/src/operators/needless_bitwise_bool.rs

## Purpose
Suggests lazy boolean operators `&&` and `||` when boolean expressions use bitwise `&` or `|` without needing eager right-side evaluation.

## Important APIs/Data Structures
`check` maps `BitAnd` to `&&` and `BitOr` to `||`.

## Control Flow
The lint requires a boolean result, a right operand shaped like a call, method call, binary expression, or unary expression, and no side effects on the right. It then suggests replacing the operator.

## Dependencies
Uses `Expr::can_have_side_effects`, type queries, snippets with syntax context, `Applicability`, and `span_lint_and_then`.

## Integration Points
Called from the non-expanded binary-expression block in `operators/mod.rs` and emits `NEEDLESS_BITWISE_BOOL`.

## Risks
Side-effect analysis is conservative. The lint intentionally does not fire when eager evaluation may be important.

## Test/Build Signals
Tests should cover pure and side-effecting right operands, boolean typing, bitwise operators, non-boolean bitwise operations, and suggestion applicability.
