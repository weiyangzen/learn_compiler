# Research: sources/rustfmt/src/closures.rs

## Purpose
Formats closure expressions, including closure headers, body block elision/insertion, last-argument closure overflow, and closure-count heuristics.

## Important APIs/data structures
Exports `rewrite_closure`, `rewrite_last_closure`, and `args_have_many_closure`. Internal helpers include `rewrite_closure_fn_decl`, `rewrite_closure_expr`, `rewrite_closure_block`, `rewrite_closure_with_block`, `needs_block`, and `is_block_closure_forced`.

## Control flow
`rewrite_closure` first formats the closure prefix from binder/const/capture/coroutine/parameters/return type, then chooses between preserving blocks, eliding simple blocks, formatting expression bodies, or inserting blocks when expression bodies cannot fit. `rewrite_last_closure` applies additional heuristics for closures at the end of call arguments.

## Dependencies
Uses rustc AST/span types, `thin_vec`, tracing, and rustfmt modules for attributes, config/style edition, expressions, items, lists, overflow items, rewrite context, shape, source map, type bounds, and utility expression classification.

## Integration points
Called by expression and call formatting logic when closures appear. It also feeds call/list layout decisions through `rewrite_last_closure` and `args_have_many_closure`.

## Risks
Adding or removing closure body braces can change parsing/semantics around attributes, unsafe/labeled/commented blocks, and expressions that require semicolons. The read source contains a duplicated `coroutine_kind` parameter in `rewrite_closure_fn_decl`, which would be a compile hazard if active. Style edition 2024 changes loop block-forcing behavior.

## Test/build signals
No local tests are present. Behavior is typically validated by rustfmt formatting fixture tests for closures, async/gen closures, block bodies, and call arguments.
