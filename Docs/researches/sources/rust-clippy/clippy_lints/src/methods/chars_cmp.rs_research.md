# Research: sources/rust-clippy/clippy_lints/src/methods/chars_cmp.rs

## Purpose
Provides shared logic for lints that replace `s.chars().next() == Some(c)` and `s.chars().last() == Some(c)`-style comparisons with `starts_with` or `ends_with`.

## Important APIs/Data Structures
The wrapper function `check` takes a `BinaryExprInfo`, a method-chain symbol list, a lint, and the suggested method name. It uses `method_chain_args`, `MaybeQPath`, HIR call expressions, and string receiver type checks.

## Control Flow
The function matches a configured method chain and verifies the other side of the binary expression is `Some(char_expr)`. It checks the chain receiver is `str`, honors equality versus inequality through optional `!`, and emits `receiver.starts_with(char)` or `receiver.ends_with(char)`.

## Dependencies
Uses `clippy_utils` diagnostics, method-chain matching, snippets, and path resolution. Rustc type APIs verify string receivers and resolve `Option::Some`.

## Integration Points
Used by `chars_next_cmp.rs` and `chars_last_cmp.rs` to implement `CHARS_NEXT_CMP` and `CHARS_LAST_CMP`.

## Risks
It must only rewrite `Option::Some` comparisons and string receivers. Non-string iterators or custom `Some` lookalikes are rejected through type/path resolution.

## Test/Build Signals
Tests should cover equality and inequality, starts/ends variants, non-string receivers, non-`Some` comparisons, reference receivers, and complex char expressions.
