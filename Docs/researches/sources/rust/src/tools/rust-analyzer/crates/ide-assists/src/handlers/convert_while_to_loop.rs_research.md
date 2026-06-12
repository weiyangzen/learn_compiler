# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_while_to_loop.rs

## Purpose
Implements `convert_while_to_loop`, rewriting a `while` loop into an unconditional `loop` with an explicit break guard.

## Important APIs/Data Structures
The entry point locates the `while` token, casts to `ast::WhileExpr`, and reads its condition and loop body. It uses `is_pattern_cond` to distinguish `while let`/pattern conditions from ordinary boolean conditions. It uses `invert_boolean_expression` to create the guard for boolean `while` loops.

## Control Flow
For ordinary boolean conditions, the assist replaces `while condition` with `loop` and inserts `if !condition { break; }` at the top of the loop body, handling single-line empty bodies with additional newline insertion. For pattern conditions, it replaces the body with a loop containing `if let PAT = expr { original_body } else { break; }`. Labels and attributes remain attached to the loop expression because the edit only replaces the header/body portions.

## Dependencies
Dependencies include syntax AST loop traits, indentation editing, `Position` insertion APIs, `ide_db::syntax_helpers::node_ext::is_pattern_cond`, and `crate::utils::invert_boolean_expression`. The transformation is syntactic and does not require HIR type information.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_while_to_loop")`. It uses a current-file syntax editor through the source-change builder.

## Risks
Boolean inversion must preserve expression semantics, especially for complex conditions. Pattern conditions require moving the whole body into an `if` then-branch, which can affect formatting and indentation. The inserted unlabeled `break` intentionally exits the newly created loop; existing labeled breaks remain in the original body.

## Test/Build Signals
Tests cover normal boolean loops, labeled loops, `while let`, attributes, and busy-wait bodies. Exact-output tests validate header replacement, inserted guard placement, and pattern-condition body restructuring.
