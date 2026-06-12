# Research: sources/rust/src/tools/clippy/clippy_lints/src/multi_assignments.rs

## Purpose
Implements `MULTI_ASSIGNMENTS`, warning on nested assignment expressions such as `a = b = c`.

## Important APIs/Data Structures
`MultiAssignments` is an early lint pass. The helper `strip_paren_blocks` peels parentheses and single-expression blocks before checking whether an expression is an assignment.

## Control Flow
`check_expr` looks for an assignment expression, then checks both target and source after peeling. If either side is itself an assignment, it emits a lint over the outer assignment span.

## Dependencies
Uses rustc AST `Expr`, `ExprKind`, `Stmt`, `StmtKind`, `EarlyContext`, and basic Clippy diagnostics.

## Integration Points
Registered as an early lint pass via `declare_lint_pass!`; it works before type checking because the suspicious shape is syntactic.

## Risks
Most nested assignments are already type errors because assignment returns `()`, but this lint targets readability and cross-language confusion. The peeling logic only handles simple one-expression blocks.

## Test/Build Signals
Tests should cover nested assignments on the left and right side, parentheses, single-expression blocks, non-assignment blocks, ordinary sequential assignments, and macro-expanded code if relevant.
