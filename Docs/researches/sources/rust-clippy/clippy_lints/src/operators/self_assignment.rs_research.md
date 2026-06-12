# Research: sources/rust-clippy/clippy_lints/src/operators/self_assignment.rs

## Purpose
Flags explicit assignments where the left and right expressions are equivalent.

## Important APIs/Data Structures
`check` is the entry point and emits `SELF_ASSIGNMENT`.

## Control Flow
For plain assignment expressions, the lint compares the assignee and assigned expression with `eq_expr_value`. If equal, it reports a message containing source snippets for both sides.

## Dependencies
Uses `eq_expr_value`, `snippet`, HIR expressions, `LateContext`, and `span_lint`.

## Integration Points
Called by `operators/mod.rs` for `ExprKind::Assign`.

## Risks
The equality comparison abstracts over some expression forms and may not model side effects from deref/index operations perfectly, matching the lint's documented limitation.

## Test/Build Signals
Tests should include fields, indexes, derefs, distinct but similar expressions, macro spans, and snippet fallback text.
