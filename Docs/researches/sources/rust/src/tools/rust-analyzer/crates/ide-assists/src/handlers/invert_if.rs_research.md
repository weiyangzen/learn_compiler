# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/invert_if.rs

## Purpose
This handler implements `invert_if`, which flips an `if` condition and swaps the then/else blocks. It targets cases like `if !x { A } else { B }` and produces `if x { B } else { A }`.

## Important APIs/Data Structures
- `invert_if(acc, ctx)` is the assist entry point.
- `ctx.find_token_syntax_at_offset(T![if])` and `T![else]` allow triggering from either keyword.
- `is_pattern_cond` rejects `if let` and related pattern conditions.
- `invert_boolean_expression` produces the logically inverted condition expression.
- `SyntaxFactory::without_mappings` supplies AST construction for the inverted condition.

## Control Flow
The assist finds an `if` or `else` keyword at the cursor and casts the parent to `ast::IfExpr`. It requires the trimmed selection to be inside the keyword range. It then requires a normal expression condition, a then branch, and an else branch that is a block rather than `else if`.

When invoked, it replaces the condition with its inverted form, then swaps the source text of the then block and else block by replacing their text ranges.

## Dependencies
The file depends on syntax token lookup, AST if-expression APIs, the node extension helper for pattern-condition detection, and the shared utility for boolean inversion.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("invert_if")`. It is a local text/AST edit and relies on the shared boolean inversion utility used elsewhere in ide-assists.

## Risks
The assist does not handle `else if` chains and intentionally rejects pattern conditions. Because block swapping is text-based, comments and formatting inside blocks are preserved, but unusual surrounding trivia depends on exact block ranges. Correctness of condition transformation depends on `invert_boolean_expression`.

## Test/Build Signals
Tests cover negated conditions, inequality/equality inversions, triggering only on the relevant keyword, rejection of `if let`, rejection of `else if`, and preservation of swapped block contents.
