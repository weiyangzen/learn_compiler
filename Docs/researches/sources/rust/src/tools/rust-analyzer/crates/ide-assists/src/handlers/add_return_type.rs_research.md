# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_return_type.rs

## Purpose
This handler inserts or replaces a function or closure return type inferred from the tail expression. It supports cursor placement either in the return-type position or on the tail expression.

## Important APIs/Data Structures
`add_return_type` is the handler. `InsertOrReplace` describes whether to insert at a position or replace an existing return type range. `FnType` distinguishes functions from closures and records whether a closure expression body must be wrapped in a block. `ret_ty_to_action`, `peel_blocks`, and `extract_tail` are the main helpers.

## Control Flow
`extract_tail` finds either a closure or function, derives the insertion/replacement action from existing return type syntax, identifies the tail expression, and validates cursor selection. The handler computes the adjusted type of `peel_blocks(tail_expr)`, rejects unit, renders it as source code in the current module, and inserts or replaces `-> Ty`. For non-block closure bodies, it also wraps the body in braces to keep syntax valid after adding `-> Ty`.

## Dependencies
It depends on `either`, HIR type display, syntax AST/token/range utilities, `match_ast`, and local assist APIs.

## Integration Points
The assist registers `AssistId::refactor_rewrite("add_return_type")`. It uses HIR semantic type inference and source-code display, and integrates with source-change builder edits for functions and closures.

## Risks
`peel_blocks` is heuristic and intentionally does not rerun inference with a fresh return variable, so branches and complex tail expressions can be imperfect. Existing non-placeholder return types suppress the assist. Whitespace insertion around `)` or `|` must preserve valid formatting.

## Test/Build Signals
Local tests cover existing `_` return types, cursor in return position, cursor on tail expressions, closures, block peeling through if/match/block forms, non-block closure wrapping, unit-return non-applicability, existing concrete return types, and missing tail expressions.
