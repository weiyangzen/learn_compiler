# Research: sources/rust/src/tools/clippy/clippy_lints/src/else_if_without_else.rs

## Purpose
This module implements `ELSE_IF_WITHOUT_ELSE`, a restriction lint for coding standards that require an `else if` chain to end with a final `else`.

## Important APIs/Data Structures
`ElseIfWithoutElse` is a simple `EarlyLintPass` over rustc AST expressions.

## Control Flow
`check_expr` matches an `if` expression whose `else` branch is another `if` expression with no `else` branch. It skips external macro expansions and emits a help diagnostic on the terminal `else if` span.

## Dependencies
The module depends on AST `ExprKind::If`, early lint context, source-map macro checks, and Clippy diagnostic helpers.

## Integration Points
This restriction lint runs before type checking and is driven purely by syntax. It supports projects that enforce exhaustive conditional chains for style or safety-guideline reasons.

## Risks
The lint does not reason about control flow or whether an empty final `else` is useful. It also only detects the direct syntactic `else if` shape.

## Test/Build Signals
Tests should include chains with and without final `else`, nested `if` inside blocks that should not count as `else if`, macro-generated chains, and diagnostic placement on the final branch.
