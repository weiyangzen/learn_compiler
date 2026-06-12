# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/assign_op_pattern.rs

## Purpose
Detects manual assignment-operation patterns such as `x = x + y` and suggests the corresponding compound assignment when evaluation order and const-stability constraints allow it.

## Important APIs/data structures
This helper exposes `check` for the parent operators module. It uses `binop_traits`, `eq_expr_value`, borrow-set helpers `mut_borrows_in_expr` and `imm_borrows_in_expr`, and `ExprUseVisitor` delegates to collect borrow bases.

## Control flow
`check` matches the RHS as a binary expression. Depending on the operator, it compares the assignee with the left or right operand, verifies the assignment trait exists and is implemented for the assignee and RHS types, skips self-recursive trait method contexts, checks borrow conflicts for non-primitive evaluation order, and verifies const-stable trait and impl methods in const contexts before emitting the assign-op suggestion.

## Dependencies
Uses HIR binary operators, typeck types, trait implementation checks, MSRV-aware const-stability queries, expression equality, const-context detection, and rustc expression-use visitor borrow callbacks.

## Integration points
Integrated by the operators lint infrastructure under `ASSIGN_OP_PATTERN`; this file is a focused checker rather than a full lint pass.

## Risks
Evaluation order differs between primitive and overloaded operators, so borrow conflict checks are needed and still conservative. Const contexts depend on stability metadata and MSRV. Expression equality can miss semantically equivalent but syntactically different assignees.

## Test/build signals
Tests should cover all supported operators, left/right commutative cases, overloaded operator impls, borrow conflicts, primitive evaluation order, const contexts, trait method bodies, MSRV behavior, and rustfix suggestions.
