# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_ifs.rs

## Purpose
Implements `NEEDLESS_IFS`, warning on statement-position `if` expressions with empty then branches and no else branch.

## Important APIs/Data Structures
`NeedlessIfs` is a late statement pass. It uses higher-level `If` extraction, source-text validation for empty blocks, context-walking for condition spans, and side-effect checks on the condition.

## Control Flow
`check_stmt` matches expression statements that are `if cond {}`. It requires an empty block, no external macro, source text containing only braces/whitespace/vertical tab, an extractable condition snippet in the same syntax context, and no proc-macro origin. If the condition may have side effects or the statement has attributes, the suggestion keeps `cond;`; otherwise it removes the whole statement.

## Dependencies
Uses HIR statements/expressions, Clippy `If` helper, source span helpers, proc-macro detection, expression side-effect analysis, and diagnostics.

## Integration Points
Registered as a late lint pass with `declare_lint_pass!`.

## Risks
Deleting the condition can remove side effects, so side-effect detection drives the replacement. Empty macro expansions, comments, and cfg-stripped code are deliberately skipped by source-text validation.

## Test/Build Signals
Tests should cover empty ifs with pure and side-effecting conditions, block-like conditions requiring parentheses, attributes on statements, comments, cfg-stripped blocks, macro expansions, non-empty branches, else branches, and proc-macro origins.
