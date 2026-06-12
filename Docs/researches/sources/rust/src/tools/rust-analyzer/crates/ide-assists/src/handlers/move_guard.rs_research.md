# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/move_guard.rs

## Purpose
Provides two inverse match-arm guard refactors: `move_guard_to_arm_body` moves a match guard condition into an `if` expression in the arm body, while `move_arm_cond_to_match_guard` lifts a leading arm-body `if` or `if/else if/else` chain into one or more guarded match arms.

## Important APIs/data structures
- `move_guard_to_arm_body(acc, ctx)` rewrites guarded arms into `=> if cond { ... }`.
- `move_arm_cond_to_match_guard(acc, ctx)` rewrites arm-body conditional expressions into guarded arms.
- `rest_arms(match_arm, selection)` collects following arms with the same pattern, optionally limited by selection.
- `parse_if_chain(if_expr)` returns ordered `(condition, then_block)` pairs plus an optional final else block.
- Syntax types include `MatchArm`, `IfExpr`, `BlockExpr`, `ElseBranch`, `Expr`, `Pat`, `ExprPrecedence`, and `SyntaxFactory`.
- `SyntaxEditor` is used for structured deletion, replacement, whitespace normalization, and multi-element replacement.

## Control flow
For moving a guard into the body:
1. Finds the current match arm and its guard.
2. Rejects when the cursor is already past the guard into the arm body.
3. Collects selected following arms with identical pattern text.
4. Folds the current arm and matching rest arms from right to left into an if/else expression chain.
5. Deletes moved guards, selected rest arms, and surrounding whitespace, then replaces the original arm expression with the generated if expression.

For moving a condition into guards:
1. Finds the match arm, pattern, body expression, and any existing arm guard.
2. Accepts either a naked `if` expression or a block whose tail expression is an `if` with no statements.
3. Rejects if the cursor is inside the then branch body.
4. Parses the if chain into condition/block pairs and optional tail block.
5. Generates replacement match arms, combining an existing guard with lifted conditions using logical `&&` and parentheses when precedence requires.
6. Adds a fallback unguarded empty-block arm when there is no else tail and the following arm is not an unguarded wildcard.

## Dependencies
- Uses `itertools` for reverse folding and interspersing replacement arms with whitespace.
- Uses rust-analyzer syntax factory utilities and `crate::utils::wrap_block`.
- Relies on AST indentation and dedent support to preserve readable formatting when moving blocks.
- Uses only local syntax information; it does not require HIR type resolution.

## Integration points
- Registered as `AssistId::refactor_rewrite("move_guard_to_arm_body")` and `AssistId::refactor_rewrite("move_arm_cond_to_match_guard")`.
- Edits are committed through `builder.add_file_edits(ctx.vfs_file_id(), editor)`.
- The pair of assists are intended to be behavior-preserving transformations inside match expressions and share helper logic within the file.

## Risks
- Pattern equivalence for merging rest arms is text-based, not semantic.
- Transforming `if/else if` chains into multiple match arms can duplicate the pattern text and depends on correct whitespace/indentation handling.
- Guard combination must preserve precedence when existing guards or lifted conditions contain lower-precedence expressions.
- The generated fallback empty arm changes syntax shape and depends on the next arm wildcard check for exhaustiveness ergonomics.

## Test/build signals
- The test module is extensive and uses `check_assist`, `check_assist_not_applicable`, and `check_assist_target`.
- Tests cover cursor range gating, naked versus non-naked ifs, blocks, else tails, wildcard fallback, same-pattern arm selection, indentation, precedence, existing guards, and multi-arm rewrites.
- Coverage markers document important branches such as non-naked if rejection, block dedent, missing else tail, wildcard handling, and expression-only tails.
