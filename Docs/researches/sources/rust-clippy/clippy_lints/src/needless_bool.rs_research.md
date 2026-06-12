# Research: sources/rust-clippy/clippy_lints/src/needless_bool.rs

## Purpose
Implements `NEEDLESS_BOOL` and `NEEDLESS_BOOL_ASSIGN`, simplifying `if` expressions whose branches return or assign boolean literals.

## Important APIs/Data Structures
Helpers include `condition_needs_parentheses`, `fetch_bool_block`, `fetch_bool_expr`, `fetch_assign`, and `is_as_argument`. `Expression` distinguishes plain boolean expressions from `return` of a boolean.

## Control Flow
`check_expr` filters to non-expanded `if` expressions with `else` branches and no comments in the span. It detects both branches producing boolean literals and emits either constant-result lints or replacement suggestions using the condition or negated condition. It separately detects assignments to the same LHS in both branches and suggests assigning from the condition, or preserving a side-effecting condition followed by a constant assignment when both assigned values match.

## Dependencies
The lint depends on Clippy HIR `higher::If`, snippet/suggestion builders, parent-expression context helpers, block/comment detection, and `SpanlessEq` for comparing assignment targets.

## Integration Points
Registered as one pass for both lints. It coordinates with surrounding syntax contexts such as else clauses, method receivers, casts, and argument positions to decide whether replacement snippets need blocks or parentheses.

## Risks
Comment detection suppresses cases where branch comments may carry meaning. Suggestions rely on snippet fidelity and context-sensitive parentheses. Assignments with side-effecting conditions are handled specially, but complex formatting can still reduce applicability.

## Test/Build Signals
Tests should cover true/false and false/true branches, `return` branches, constant true/false results, bool assignments, same and different assignment values, else-if contexts, casts/method calls/arguments, comments, macro expansions, and block-like conditions.
