# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/remove_parentheses.rs

## Purpose
Implements `remove_parentheses`, which removes redundant parentheses around an expression when AST precedence rules say they are unnecessary.

## Important APIs/data structures
- `remove_parentheses(acc, ctx)` is the assist entry point.
- `ast::ParenExpr` is the target node.
- `expr.needs_parens_in(&parent)` decides semantic syntactic safety.
- `Position::before` and syntax factory whitespace insertion avoid token gluing.
- Token kinds such as `&`, `!`, `(`, `[`, and `{` are treated as no-space-needed prefixes.

## Control flow
1. Finds a parenthesized expression at the cursor.
2. Requires the cursor or trimmed selection to be on one of the paren tokens.
3. Extracts the inner expression and parent syntax node.
4. Rejects when removing parens would violate precedence or grammar according to `needs_parens_in`.
5. Registers a refactor targeting the paren expression.
6. On edit, checks the previous token and inserts a space before the expression if removal would glue tokens together.
7. Replaces the full paren expression with the inner expression syntax.

## Dependencies
- Depends on rust-analyzer syntax precedence logic.
- Uses local syntax editing and token inspection only.
- Does not require HIR.

## Integration points
- Registered as `AssistId::refactor("remove_parentheses")`.
- Integrates with syntax factory whitespace creation and source editor replacement.

## Risks
- Safety depends on `needs_parens_in`; new Rust syntax or precedence changes need updates there.
- Cursor gating may make the assist unavailable when cursor is inside the expression rather than on parens.
- Whitespace insertion is a targeted heuristic for cases like `match(true)`.

## Test/build signals
- Tests cover simple expressions, closures, if-let chains, associativity, precedence, try operators, function arguments, comparisons, casts, method calls, ranges, and token-spacing cases.
- Not-applicable tests are important because removing parens can silently change parse trees.
