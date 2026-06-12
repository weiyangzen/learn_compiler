# Research: sources/rust-clippy/clippy_lints/src/operators/assign_op_pattern.rs

## Purpose
Detects manual assignment-operation patterns such as `a = a + b` or primitive commutative `a = b + a` and suggests `a += b`.

## Important APIs/Data Structures
The exported `check` function emits `ASSIGN_OP_PATTERN`. It uses `eq_expr_value` to compare the assignee with occurrences in the RHS, `binop_traits` to find the assignment-capable trait, and local helper delegates to collect borrows.

## Control Flow
`check` matches a binary RHS, ensures the assignee appears exactly once, verifies the corresponding binary trait is implemented for the assignee and RHS type, and skips cases inside the trait method itself. For non-primitive operands it compares mutable borrows in the assignee with immutable borrows in the RHS to avoid evaluation-order changes. Const contexts require stable const trait methods and impl methods before suggesting.

## Dependencies
Uses HIR binary expressions, expression visitors without closures, expr-use visitor delegates, trait resolution, MSRV-aware const-fn stability checks, source text spans, and Clippy operator helpers.

## Integration Points
Called by the parent operators lint when assignment expressions are analyzed.

## Risks
Borrow liveness is approximated, causing false negatives. Const-stability checks depend on MSRV and trait implementation metadata.

## Test/Build Signals
Tests should cover direct and commutative forms, non-commutative ops, overloaded operators, borrow conflicts, const contexts, trait method bodies, duplicate assignee occurrences, and rustfix suggestions.
