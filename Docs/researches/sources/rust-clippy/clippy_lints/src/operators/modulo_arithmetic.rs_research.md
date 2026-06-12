# Research: sources/rust-clippy/clippy_lints/src/operators/modulo_arithmetic.rs

## Purpose
Warns on modulo arithmetic where negative operands or signed/floating types can have language-specific semantics.

## Important APIs/Data Structures
`check` is the entry point. `OperandInfo` records string representation, negativity, and integral-ness. Helpers analyze constant and non-constant operands.

## Control Flow
For `%`, the lint optionally skips comparisons to zero. It tries to evaluate both operands as constants; if both are known and signs differ, it reports. Otherwise, it reports when the left operand type might be negative.

## Dependencies
Uses `ConstEvalCtxt`, `Constant`, `sext`, HIR parent lookup, type queries, and `span_lint_and_then`.

## Integration Points
Called for binary `%` and assignment `%=` from `operators/mod.rs`, with a configuration flag for comparison-to-zero allowance.

## Risks
For non-constant operands, the analysis is necessarily conservative. Floating formatting uses three decimals, so diagnostic text is explanatory rather than exact.

## Test/Build Signals
Tests should cover signed constants with differing signs, unsigned exclusion, floats, non-constant signed values, comparison-to-zero allowance, and assignment operators.
