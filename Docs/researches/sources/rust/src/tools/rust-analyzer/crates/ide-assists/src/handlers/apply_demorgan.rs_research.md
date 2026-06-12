# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/apply_demorgan.rs

## Purpose
This handler provides two De Morgan assists for rust-analyzer: `apply_demorgan` rewrites boolean `&&`/`||` expressions by inverting operands and the operator, and `apply_demorgan_iterator` rewrites negated iterator-style predicates such as `!iter.any(...)` into the opposite method with an inverted closure body. Both assists are registered as `refactor_rewrite` actions under the shared "Apply De Morgan's law" group.

## Important APIs/Data Structures
- `apply_demorgan(acc, ctx)` locates a binary expression or a `!(...)` wrapped binary expression at the cursor and registers the syntax replacement.
- `apply_demorgan_iterator(acc, ctx)` locates a method call at the cursor or behind a leading `!`, validates `all`/`any` or option predicate methods, and edits method name, closure tails, and outer negation.
- `validate_method_call_expr` checks method names and, for `all`/`any`, uses semantic type checks against `core::iter::Iterator`.
- `SyntaxEditor`, `SyntaxFactory`, `Position`, `VecDeque`, `for_each_tail_expr`, and `walk_expr` drive tree-aware rewriting.
- `invert_boolean_expression`, `precedence`, and `needs_parentheses_in` preserve boolean semantics and required parentheses.

## Control Flow
`apply_demorgan` first determines the binary expression from either a bang-parenthesized form or a binary expression under the logical operator token. It climbs to the outermost binary expression with the same operator, rejects pattern conditions, swaps `&&` and `||`, then breadth-first rewrites operands: same-operator child binary expressions are expanded, other operands are inverted and parenthesized when precedence requires. The final edit either removes a double negation, keeps/replaces enclosing parentheses, or wraps the result in `!(...)`.

`apply_demorgan_iterator` validates the method call, requires a closure argument, toggles `all`/`any` or `is_some_and`/`is_none_or`, visits tail expressions and explicit `return` payloads inside the closure, and toggles the leading `!` around the method call.

## Dependencies
The file depends on `ide_db` syntax helpers, `FamousDefs` for resolving `core::iter::Iterator`, and the `syntax` AST/editor factory APIs. It also depends on local assist infrastructure and the shared boolean inversion utility.

## Integration Points
The assists are called by the ide-assists handler registry and emit edits through `Assists`. They integrate with semantic analysis through `ctx.sema`, with current file edits through `ctx.vfs_file_id()`, and with coverage markers used by the colocated tests.

## Risks
The expression assist is sensitive to operator precedence, double negation, and pattern-guard contexts; missing one of these can produce different runtime behavior. Iterator rewriting is riskier inside closures with `break`, `return`, and nested tail positions because every effective boolean tail must be inverted exactly once. The `is_some_and`/`is_none_or` path is name-based and does not perform the same trait check as iterator methods.

## Test/Build Signals
The file has a large `#[cfg(test)]` module using rust-analyzer assist test helpers and `cov_mark` checks. Tests cover comparison inversion, parenthesis preservation, pattern-condition rejection, nested logical expressions, iterator `all`/`any`, option predicate conversion, cursor placement, and closure control-flow tails.
