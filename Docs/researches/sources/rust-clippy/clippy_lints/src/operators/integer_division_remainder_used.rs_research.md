# Research: sources/rust-clippy/clippy_lints/src/operators/integer_division_remainder_used.rs

## Purpose
Restricts default integer division and remainder operators, primarily for contexts such as constant-time or cryptographic code.

## Important APIs/Data Structures
`check` accepts an operator, operands, and span. It emits `INTEGER_DIVISION_REMAINDER_USED`.

## Control Flow
The lint matches `/` or `%`, verifies both operands peel to built-in signed or unsigned integer types, and reports the source callsite span.

## Dependencies
Uses rustc HIR and AST `BinOpKind`, `LateContext` type information, `ty::{Int, Uint}`, and `span_lint`.

## Integration Points
Called from the operator pass for binary expressions.

## Risks
It does not distinguish overloaded trait implementations from default integer operations beyond operand type. It is intentionally broad.

## Test/Build Signals
Tests should cover `/`, `%`, references to integers, non-integer operands, macro callsites, and lint message operator spelling.
