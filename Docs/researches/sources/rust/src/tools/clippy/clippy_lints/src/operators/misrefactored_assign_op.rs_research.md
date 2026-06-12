# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/misrefactored_assign_op.rs

## Purpose

Detects suspicious assignment-operator forms where the assigned variable appears again inside the right-hand operation, such as `a += a + b`.

## Important APIs/Data Structures

`check` analyzes `AssignOp` expressions. `lint_misrefactored_assign_op` emits two possible repairs. `is_commutative` lists operators where the duplicated assignee may appear on either side.

## Control Flow

When the right side is a binary operation with the same operator as the assignment, the lint compares the assignment left side to the inner left operand, or to the inner right operand for commutative operators. It suggests either the likely short form `a += b` or the explicit longer assignment.

## Dependencies

Depends on `eq_expr_value`, source text recovery, Clippy suggestion helpers, rustc HIR assign/binary operators, and diagnostics.

## Integration Points

Called from the `ExprKind::AssignOp` arm of `Operators::check_expr`.

## Risks

The lint cannot know whether the author intended `a += b` or a fully expanded assignment, so both suggestions are marked maybe-incorrect. Source text must be available for suggestions.

## Test/Build Signals

Signals include UI tests for commutative and non-commutative operators, missing source snippets, nested right-hand expressions, and suggestion alternatives.
