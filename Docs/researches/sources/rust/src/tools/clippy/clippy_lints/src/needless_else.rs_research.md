# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_else.rs

## Purpose
Implements `NEEDLESS_ELSE`, removing empty `else` branches.

## Important APIs/Data Structures
`NeedlessElse` is an early pass over AST expressions. It uses span range trimming, source-text checks, and `IntoSpan` to target the `else` branch range after the then block.

## Control Flow
`check_expr` matches `if` expressions with an `else` block. It skips expansions, requires the else block to have no statements, computes the source range from the end of the then block to the end of the whole expression, and rejects ranges containing `/` or `#` to avoid comments and cfg-stripped code. It then suggests deleting the range.

## Dependencies
Uses rustc AST expressions, `EarlyContext`, Clippy source span helpers, and diagnostics.

## Integration Points
Registered as an early lint pass via `declare_lint_pass!`.

## Risks
The source-text filter is intentionally conservative and may miss empty elses containing comments or attributes. Span trimming must delete the correct punctuation and braces.

## Test/Build Signals
Tests should cover empty else branches, else branches with comments, cfg attributes, whitespace variations, macro expansions, non-empty else branches, and nested if/else constructs.
