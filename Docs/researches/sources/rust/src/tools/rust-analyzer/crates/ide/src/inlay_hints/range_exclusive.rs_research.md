# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/range_exclusive.rs

## Purpose

This file implements range-exclusive inlay hints. It displays `<` after `..` in bounded exclusive ranges to clarify that the upper bound is excluded.

## Important APIs/Data Structures

- `hints` is the entry point for any `impl ast::RangeItem`.
- `ast::RangeItem::end` and `op_token` inspect range bounds and operator syntax.
- `inlay_hint` builds the shared `InlayHint`.
- Output uses `InlayKind::RangeExclusive` and label `<`.

## Control Flow

The function only proceeds when `range_exclusive_hints` is enabled and the range has an end bound. It then checks that the operator token exists and is the exclusive `..` token rather than `..=`. If so, it pushes a hint after the operator token.

## Dependencies

The file uses `FamousDefs` only for entry point consistency, syntax `RangeItem`, `SyntaxToken`, token macro `T`, and crate-local inlay types/config.

## Integration Points

The main inlay traversal can call this for both range expressions and range patterns because both implement `RangeItem`. The hint has no text edit and no resolve parent because it is purely explanatory.

## Risks

The implementation deliberately excludes unbounded upper ranges and inclusive ranges. It is token-kind based, so malformed or partially typed ranges may simply produce no hint. Because it emits a symbol-only label, client styling needs to make the hint distinguishable from source punctuation.

## Test/Build Signals

Tests cover bounded expression ranges, unbounded expression ranges, inclusive expression ranges, bounded range patterns, unbounded patterns, and inclusive patterns.
