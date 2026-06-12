# Research: sources/rust-clippy/clippy_lints/src/needless_ifs.rs

## Purpose
Implements `NEEDLESS_IFS`, a complexity lint that removes `if condition {}` statements with empty then branches and no else branch, preserving the condition as a statement when it may have side effects.

## Important APIs/Data Structures
`NeedlessIfs` is the late pass. It uses `higher::If` to identify if expressions, `SpanRangeExt`/`walk_span_to_context` to inspect source text, and `Expr::can_have_side_effects` to decide whether to preserve the condition.

## Control Flow
`check_stmt` matches statement-position `if` expressions with no else branch and an empty then block. It skips external macros, block source text that contains anything besides braces/whitespace/vertical-tab macro artifacts, proc-macro expressions, and contexts where condition source cannot be recovered. It suggests removing the whole statement, or replacing it with `condition;` when the condition can have side effects or the statement has attributes.

## Dependencies
The lint depends on HIR statement/expression kinds, Clippy higher-level if parsing, proc-macro detection, source-context walking, and rustc side-effect classification.

## Integration Points
Registered by `declare_lint_pass!(NeedlessIfs => [NEEDLESS_IFS])`. It complements other no-effect lints by preserving side-effecting conditions and leaving pure condition removal to broader no-effect analysis.

## Risks
Side-effect detection is conservative and source-text filtering is intentionally strict to avoid deleting comments, cfg-stripped code, or macro artifacts. Conditions beginning with `{` are parenthesized when preserved to avoid parsing as a block statement.

## Test/Build Signals
Tests should cover empty ifs with pure conditions, side-effecting conditions, block-like conditions, attributes on statements, comments/cfg in empty blocks, macro/proc-macro contexts, else branches, non-empty branches, and source-context mismatches.
