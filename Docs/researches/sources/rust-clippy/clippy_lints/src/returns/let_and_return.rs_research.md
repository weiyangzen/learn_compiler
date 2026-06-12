# Research: sources/rust-clippy/clippy_lints/src/returns/let_and_return.rs

## Purpose
This file implements the `LET_AND_RETURN` helper for the returns lint module. It detects a block ending with `let x = expr; x` and suggests returning `expr` directly.

## Important APIs/Data Structures
`check_block` is the exported module entry point. `last_statement_borrows` scans an initializer for calls returning non-static lifetimes, preserving pre-2024 edition behavior around temporary lifetimes.

## Control Flow
`check_block` requires a final block expression, a last let statement with no type annotation, no `else`, no attributes, an initializer, and a simple binding returned by the final expression. It rejects macro spans and non-whitespace between statement and return expression. The suggestion removes the let statement and replaces the final expression with the initializer, adding parentheses or `as _` when needed.

## Dependencies
It uses Clippy diagnostics, snippets, expression visitors, function def-id lookup, binary precedence helpers, non-whitespace span checks, edition checks, HIR block/statement/pattern APIs, and type adjustments.

## Integration Points
`returns/mod.rs` calls `let_and_return::check_block` from the `Return` lint pass. The lint constant itself is declared in `returns/mod.rs`.

## Risks
Inlining an initializer can change temporary lifetimes, coercions, or precedence. The helper guards lifetime-sensitive cases before Edition 2024 and handles parentheses/coercion suggestions carefully.

## Test/Build Signals
Tests should cover basic let-and-return, type annotations, attributes, macro spans, binary expressions, coercions needing `as _`, temporary borrow lifetime cases, editions, and comments/whitespace. Build risks include HIR let-statement and edition APIs.
