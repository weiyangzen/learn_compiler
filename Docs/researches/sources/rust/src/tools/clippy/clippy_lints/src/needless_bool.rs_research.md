# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_bool.rs

## Purpose
Implements `NEEDLESS_BOOL` and `NEEDLESS_BOOL_ASSIGN`, simplifying `if` expressions that return or assign boolean literals.

## Important APIs/Data Structures
`Expression` distinguishes boolean literal expressions from `return` of boolean literals. Helpers include `condition_needs_parentheses`, `fetch_bool_block`, `fetch_bool_expr`, `fetch_assign`, and `is_as_argument`.

## Control Flow
`check_expr` recognizes non-expanded `if`/`else` expressions without comments. It compares both branches for boolean literals and suggests the condition or negated condition, handling returns, else-clause blockification, method receiver contexts, casts, and parenthesization. It separately detects assignments to the same LHS in both branches and suggests a direct assignment.

## Dependencies
Uses higher-level `If` extraction, snippet/suggestion utilities, `SpanlessEq`, parent-expression helpers, comment detection, HIR expression peeling, and diagnostics.

## Integration Points
Registered as `NeedlessBool` late pass over two lints.

## Risks
Suggestions must preserve syntax in expression, statement, cast, receiver, and else contexts. Comments suppress the lint to avoid deleting documented branches. Constant identical branches are linted without a rewrite.

## Test/Build Signals
Tests should cover true/false and false/true branches, returns, assignments, identical booleans, comments, nested blocks, casts, method receivers, else-if contexts, side-effecting conditions, and macro expansions.
