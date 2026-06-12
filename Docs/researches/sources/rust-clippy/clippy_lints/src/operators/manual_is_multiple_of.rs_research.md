# Research: sources/rust-clippy/clippy_lints/src/operators/manual_is_multiple_of.rs

## Purpose
Replaces unsigned integer divisibility checks written as remainder comparisons with `.is_multiple_of()`.

## Important APIs/Data Structures
`check` coordinates detection. `uint_compare_to_zero` extracts the `%` expression from comparisons to zero. `deref_sugg` removes reference layers for suggestions.

## Control Flow
After MSRV gating, the lint recognizes `%` compared to zero with `==`, `!=`, `>`, or reversed forms. It requires unsigned operand types and certain expression types, then suggests either `x.is_multiple_of(y)` or its negation.

## Dependencies
Uses `is_zero_integer_const`, MSRV constants, `Sugg`, `expr_type_is_certain`, type inspection, and `span_lint_and_sugg`.

## Integration Points
Called from the operator pass on non-expanded binary expressions and emits `MANUAL_IS_MULTIPLE_OF`.

## Risks
Only unsigned integers are handled. Suggestion correctness depends on type certainty and correct dereferencing of divisor expressions.

## Test/Build Signals
Tests should cover equality, inequality, greater-than and reversed comparisons, reference operands, signed exclusions, uncertain types, and MSRV gating.
