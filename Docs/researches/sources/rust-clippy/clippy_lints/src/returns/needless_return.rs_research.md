# Research: sources/rust-clippy/clippy_lints/src/returns/needless_return.rs

## Purpose
This file implements the `NEEDLESS_RETURN` helper. It finds final-position `return` statements in functions, closures, blocks, if/else branches, and match arms where an expression would suffice.

## Important APIs/Data Structures
`RetReplacement` models replacement forms: empty text, `{}`, `()`, parenthesized expressions, or raw expressions. Key functions are `check_fn`, `check_block_return`, `check_final_expr`, `emit_return_lint`, and `extend_span_to_previous_non_ws`.

## Control Flow
`check_fn` dispatches closure versus function/method behavior. `check_block_return` finds final block expressions or semicolon statements and accumulates semicolon spans to remove. `check_final_expr` recursively descends into final `return`, `if`, and normal `match` arms, rejecting yeet desugarings, droppable temporary lifetime leaks, macro/proc-macro spans, and most attributed return expressions except matching `#[expect(clippy::needless_return)]`. It then emits a multipart suggestion.

## Dependencies
It uses Clippy helpers for diagnostics, snippets, precedence, proc-macro detection, cfg/comment-sensitive spans, semicolon lookup, droppable temporary analysis, rustc HIR, type information, lint levels, and spans.

## Integration Points
`returns/mod.rs` calls `check_fn`. It shares the lint constant from the parent module and performs special handling for `#[expect]` on `needless_return`, style, all, or warnings.

## Risks
Removing `return` can change type coercions, temporary lifetimes, semicolon requirements, or attribute behavior. The implementation tracks replacement form and semicolon spans to preserve compileability.

## Test/Build Signals
Tests should cover functions, closures, empty returns, match arms, if/else, semicolon removal, attributes and expect handling, yeet desugaring, proc macros, cfg after final statements, and temporary lifetime leaks. Build risks include HIR attrs, lint-level, and span APIs.
