# Research: sources/rust-clippy/clippy_lints/src/neg_multiply.rs

## Purpose
Suggests replacing multiplication by negative one with unary negation, such as `x * -1` to `-x`.

## Important APIs/Data Structures
Defines `NEG_MULTIPLY`. `check_mul` validates the literal value using MIR constants and constructs precedence-aware source suggestions. `is_in_parens_with_postfix` preserves grouping before method calls.

## Control Flow
`check_expr` matches binary multiplication where exactly one side is a unary negated literal. `check_mul` accepts integer and floating negative one constants, verifies the other operand is numeric, obtains a context-aware snippet, then inserts parentheses when precedence or postfix method-call grouping requires it.

## Dependencies
Uses Clippy const evaluation, source snippets, parent expression lookup, suggestion parenthesis helpers, rustc expression precedence, and HIR operator nodes.

## Integration Points
Runs late so operand type information is available and suggestions can avoid nonnumeric or overloaded-looking cases.

## Risks
Macro snippets reduce applicability. Parentheses around method-call postfixes are subtle because removing grouping can change the expression receiving the method call.

## Test/Build Signals
Tests should cover lhs/rhs `-1`, floats including f16/f128, precedence-sensitive expressions, method-call postfixes, double-negative operands, macro spans, and rustfix output.
