# Research: sources/rust/src/tools/clippy/clippy_lints/src/neg_multiply.rs

## Purpose
Replaces multiplication by negative one, such as `x * -1`, with direct negation, such as `-x`.

## Important APIs/data structures
The late lint `NEG_MULTIPLY` recognizes multiplication where either operand is `Unary(Neg, lit)`. `check_mul` validates that the literal is numeric one and that the other operand has a numeric type.

## Control flow
`check_expr` filters to binary multiplication and ignores cases where both sides are unary. `check_mul` converts the literal to a MIR constant, accepts integer and floating one values, extracts the other operand snippet, determines precedence and postfix-method-call grouping, and emits a replacement.

## Dependencies
Uses Clippy constant conversion, snippet helpers, parent expression lookup, `has_enclosing_paren`, rustc precedence, and HIR numeric type checks.

## Integration points
Runs after type checking to confirm the non-literal operand is numeric. Source-context aware snippets preserve macro applicability and parentheses.

## Risks
Suggestion correctness depends on preserving precedence and method-call grouping, especially `(expr * -1).method()`. Macro snippets may reduce applicability.

## Test/build signals
Tests should cover left/right `-1`, floats including f16/f128, expressions needing parentheses, method-call postfix cases, macro operands, and both-unary operands.
