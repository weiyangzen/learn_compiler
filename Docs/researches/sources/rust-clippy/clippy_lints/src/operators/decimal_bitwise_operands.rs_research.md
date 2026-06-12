# Research: sources/rust-clippy/clippy_lints/src/operators/decimal_bitwise_operands.rs

## Purpose
Warns when decimal integer literals are used as operands to bitwise operators, encouraging binary, hexadecimal, or octal notation for readability.

## Important APIs/Data Structures
`check` is the entry point. `check_expr` recursively peels blocks, casts, unary expressions, and address-of expressions to find literals. `NumericLiteral` parses source spelling.

## Control Flow
For `&`, `|`, and `^`, both operands are examined. Multi-digit decimal literals are linted unless they are powers of two or one less than a power of two.

## Dependencies
Uses `numeric_literal::format`, `SpanRangeExt::get_source_text`, `LitKind::Int`, `Pu128`, and `span_lint_and_help`.

## Integration Points
Called for binary expressions and assignment operators in `operators/mod.rs`, but only outside expansion spans.

## Risks
Source text is required to distinguish decimal from non-decimal forms. The power-of-two exemption is heuristic and may skip values users still consider unclear.

## Test/Build Signals
Tests should exercise binary and assign operators, suffix preservation, casts/unary wrappers, single digits, powers of two, decimal-only triggering, and macro expansion exclusions.
