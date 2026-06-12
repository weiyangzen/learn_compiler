# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/integer_division_remainder_used.rs

## Purpose

Implements a restriction lint that disallows default integer division and remainder operations, primarily for contexts where such operations are not acceptable.

## Important APIs/Data Structures

`check` receives the operator, both operands, and the expression span. It emits INTEGER_DIVISION_REMAINDER_USED for `/` or `%` when both peeled operand types are signed or unsigned integers.

## Control Flow

The control flow is a compact chain: filter `Div` or `Rem`, read both operand types, require both to peel to integer kinds, then lint at the source callsite with the operator text.

## Dependencies

Depends on rustc AST `BinOpKind`, HIR expressions, rustc `ty::Int`/`ty::Uint`, and Clippy diagnostics.

## Integration Points

Called by `Operators::check_expr` for binary expressions. Its diagnostic surface overlaps intentionally with `integer_division` but has a different lint category and policy purpose.

## Risks

Because it is a restriction lint, it does not attempt to identify constant-time alternatives or safe special cases such as powers of two.

## Test/Build Signals

Signals are UI tests for integer division and remainder, references that peel to integers, non-integer operands, and macro callsite spans.
