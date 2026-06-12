# Research: sources/rust-clippy/clippy_lints/src/operators/misrefactored_assign_op.rs

## Purpose
Finds likely mistakes where an assignment operator repeats the assignee inside the right-hand expression, such as `a += a + b`.

## Important APIs/Data Structures
`check` inspects assignment-operator expressions. `lint_misrefactored_assign_op` builds two alternative suggestions. `is_commutative` classifies binary operators.

## Control Flow
If the right-hand side is a binary expression using the same operator as the assignment, the lint checks whether the assignment target equals either operand, allowing right-side matching only for commutative operators.

## Dependencies
Uses `eq_expr_value`, source text extraction, `sugg::make_binop`, HIR `BinOpKind`, and diagnostic suggestions.

## Integration Points
Called by `Operators::check_expr` for `ExprKind::AssignOp` and emits `MISREFACTORED_ASSIGN_OP`.

## Risks
The lint cannot know whether the intended expression was `a = a op a op b` or `a op= b`, so suggestions are maybe incorrect.

## Test/Build Signals
Tests should include commutative and non-commutative operators, missing source text, equivalent assignee expressions, and both suggestion paths.
