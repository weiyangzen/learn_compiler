# Research: sources/rust/src/tools/rustfmt/src/closures.rs

## Purpose
This module formats Rust closures, including parameters, binder syntax, const/static/async/gen/move/use modifiers, return types, and body bracing decisions.

## Important APIs/Data Structures
Key functions are `rewrite_closure`, `rewrite_closure_fn_decl`, `rewrite_last_closure`, `args_have_many_closure`, `rewrite_closure_expr`, `rewrite_closure_block`, and `rewrite_closure_with_block`. Helper predicates include `needs_block`, `veto_block`, `is_block_closure_forced`, and `expr_requires_semi_to_be_stmt`.

## Control Flow
Formatting first rewrites the closure prefix and computes body shape. Block bodies may be reduced to expression bodies when safe; expression bodies are formatted inline when they fit or wrapped in a synthesized block when allowed. Last-argument closures get special formatting to avoid poor overflow layouts. Body-brace choices consider unsafe blocks, comments, labels, attributes, macro context, return types, and style edition.

## Dependencies
It depends on rustc AST types, attribute helpers, expression/block rewriting, list formatting, parameter span helpers, bound parameter rewriting, shape utilities, and style-edition config.

## Integration Points
Expression formatting calls `rewrite_closure`, and call formatting can call `rewrite_last_closure` for final closure arguments. Chain formatting also depends on closure output when method calls contain closures.

## Risks
Adding or removing braces around closure bodies can alter parsing or statement/expression semantics, so this module intentionally contains many vetoes and fallbacks. New closure syntax requires careful prefix handling.

## Test/Build Signals
Formatting fixtures for closures with attributes, comments, return types, async/gen/static/move/use, control-flow bodies, macros, and final method-call closures are essential validation.
