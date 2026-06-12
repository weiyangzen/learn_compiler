# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/flip_binexpr.rs

## Purpose

This file implements two rewrite assists: `flip_binexpr`, which swaps operands of a binary expression, and `flip_range_expr`, which swaps or moves range expression bounds around the range operator.

## Important APIs and Data Structures

- `flip_binexpr(acc, ctx)` operates on `ast::BinExpr`.
- `flip_range_expr(acc, ctx)` operates on `ast::RangeExpr`.
- `FlipAction` classifies binary operators as flippable, flippable with an operator replacement, or not flippable.
- `ast::BinaryOp`, `ast::CmpOp`, and `SyntaxKind` represent operator semantics and replacement tokens.

## Control Flow

For binary expressions, the assist requires the cursor selection to be on the operator token. It finds lhs and rhs and, for chains of the same binary operator, narrows the lhs to the rightmost same-precedence nested lhs expression so flipping `a + b + c` can swap adjacent operands. Assignment operators are rejected. Ordering comparisons flip operands and reverse the operator (`<` to `>`, `<=` to `>=`, and vice versa). Other binary operators simply swap syntax nodes.

For range expressions, the assist requires the cursor on the range operator and at least one bound. If both bounds exist, it swaps them. If only one bound exists, it deletes that bound from one side and inserts it on the other side of the operator.

## Dependencies

The file depends only on syntax AST nodes, operator kinds, and `SyntaxEditor`. It does not use HIR or semantic analysis.

## Integration Points

The assists are registered as `AssistId::refactor_rewrite("flip_binexpr")` and `AssistId::refactor_rewrite("flip_range_expr")`. The target range is the operator token, which gives clients precise code-action targeting.

## Risks

The binary assist is syntax-preserving rather than semantics-aware. It allows flipping non-commutative operators other than assignments and only adjusts comparison direction, so the transformed expression may change semantics for arithmetic, logical short-circuiting, or overloaded operators. The lhs narrowing for same-operator chains is a local syntactic heuristic. Range flipping must be careful around inclusive/exclusive range syntax and missing endpoints.

## Test and Build Signals

Tests cover target selection on the operator, assignment inapplicability, equality and ordering comparison rewrites, complex expressions, chained arithmetic/cmp lhs behavior, and use inside match arms. Range tests in this file cover bounded and unbounded endpoint flipping. The test harness uses target and rewrite checks from `crate::tests`.
