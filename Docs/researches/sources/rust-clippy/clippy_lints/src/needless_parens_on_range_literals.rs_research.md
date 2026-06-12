# Research: sources/rust-clippy/clippy_lints/src/needless_parens_on_range_literals.rs

## Purpose
Warns when range bounds are literal expressions wrapped in unnecessary parentheses, such as `(0)..10`.

## Important APIs/Data Structures
Defines `NEEDLESS_PARENS_ON_RANGE_LITERALS`. `higher::Range::hir` abstracts the HIR range expression. `check_for_parens` inspects bound expressions and creates the replacement suggestion.

## Control Flow
`check_expr` identifies range expressions and checks both start and end bounds. `check_for_parens` skips unsuffixed float literals in the range start, detects parenthesized literal bounds by comparing literal and expression span widths plus source text, then suggests replacing the whole bound span with the literal span.

## Dependencies
Uses `clippy_utils::higher`, source snippets, rustc AST literal kinds, HIR expressions, and diagnostics applicability.

## Integration Points
This pass is independent but shares range normalization conventions with other Clippy lints that use `higher::Range`.

## Risks
Source-text probing is required because HIR does not preserve parentheses directly. Float starts are skipped to avoid changing parsing around range syntax.

## Test/Build Signals
UI/rustfix tests should cover inclusive/exclusive ranges, start and end bounds, float starts, suffixed literals, macro spans, and already-unparenthesized literals.
