# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/log_division.rs

## Purpose
Detects change-of-base patterns like `x.ln() / y.ln()` or `x.log(base) / y.log(base)` and suggests `x.log(y)` under `SUBOPTIMAL_FLOPS`.

## Important APIs/Data Structures
`are_same_base_logs` checks that two method-call expressions use the same logarithm method and, for `.log(base)`, equivalent base arguments.

## Control Flow
`check` matches division expressions. It verifies both operands are compatible log method calls, extracts their receivers, and emits a suggestion replacing the division with a single `.log(...)` call.

## Dependencies
Uses `eq_expr_value`, `Sugg`, HIR binary/method call structures, syntax contexts, and the shared lint.

## Integration Points
Called by the floating-point dispatcher for non-method expressions in std contexts outside const contexts.

## Risks
The suggestion assumes the mathematical change-of-base interpretation is clearer and suitable. It only handles direct log method calls and equivalent base expressions.

## Test/Build Signals
Tests should include `ln`, `log2`, `log10`, matching `.log(base)`, mismatched bases, mismatched methods, nested receivers, and snippets needing parentheses.
