# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/erasing_op.rs

## Purpose

Detects arithmetic or bitwise operations that always erase their result to zero, such as `x * 0`, `0 / x`, or `x & 0`.

## Important APIs/Data Structures

`check` dispatches `Mul`, `BitAnd`, and `Div`. `check_op` constant-evaluates the erasing operand. `different_types` avoids linting when the operation's result type differs from the other operand's peeled type.

## Control Flow

For commutative erasing operators it checks both operands; for division it checks only the left numerator. If the candidate operand evaluates to integer zero and the nonzero operand's type matches the parent expression type, the lint emits ERASING_OP.

## Dependencies

Uses Clippy const evaluation, `same_type_modulo_regions`, `TypeckResults`, HIR `BinOpKind`, and `span_lint`.

## Integration Points

Called by `Operators::check_expr` for binary expressions outside macro-expansion filters in the surrounding pass.

## Risks

The type-equality guard avoids cases where zero participates in coercions, but may also miss useful warnings. It only handles integer zero constants.

## Test/Build Signals

Tests should cover multiplication, bit-and, zero numerator division, type coercions, constants through refs, and nonzero operands.
