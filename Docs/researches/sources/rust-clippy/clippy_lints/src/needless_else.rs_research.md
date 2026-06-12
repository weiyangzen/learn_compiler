# Research: sources/rust-clippy/clippy_lints/src/needless_else.rs

## Purpose
Implements `NEEDLESS_ELSE`, a style lint that removes empty `else {}` branches from `if` expressions.

## Important APIs/Data Structures
`NeedlessElse` is an early lint pass. It uses source span ranges from the end of the then block to the end of the full if expression to remove the entire else clause.

## Control Flow
`check_expr` matches AST `if` expressions with an `else` block, skips macro expansions, requires the else block to have no statements, trims leading whitespace from the removal range, checks that the source text contains no comments or `#[cfg]` markers, and emits a machine-applicable empty replacement.

## Dependencies
The lint depends on rustc AST expressions, Clippy span range utilities, and `span_lint_and_sugg`.

## Integration Points
It is registered with `declare_lint_pass!(NeedlessElse => [NEEDLESS_ELSE])` and runs early because it only needs source syntax.

## Risks
The source-text guard is intentionally conservative; any `/` or `#` in the removable range suppresses the lint to avoid deleting comments or cfg'd code. It only handles empty block-form else clauses.

## Test/Build Signals
Tests should cover empty else blocks, else blocks with comments, cfg attributes, macro expansions, whitespace formatting, non-empty else blocks, and else-if forms that should not be treated as empty blocks.
