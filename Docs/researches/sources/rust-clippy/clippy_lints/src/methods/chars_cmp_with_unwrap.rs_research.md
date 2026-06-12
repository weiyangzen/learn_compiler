# Research: sources/rust-clippy/clippy_lints/src/methods/chars_cmp_with_unwrap.rs

## Purpose
Provides shared logic for replacing `s.chars().next().unwrap() == 'x'` and last-character unwrap comparisons with `starts_with` or `ends_with`.

## Important APIs/Data Structures
The `check` function takes `BinaryExprInfo`, a chain-method list, a lint, and a suggested method name. It recognizes char literals on the other side of the comparison and uses method-chain matching.

## Control Flow
If the configured method chain is present and the other operand is a char literal, the lint emits a suggestion using the original string receiver and the suggested method. It preserves negated comparisons by prefixing the expression with `!`.

## Dependencies
Uses `clippy_utils` diagnostics, method-chain matching, snippets, and rustc HIR literal APIs.

## Integration Points
Used by `chars_next_cmp_with_unwrap.rs` and `chars_last_cmp_with_unwrap.rs` for unwrap-specific forms of `CHARS_NEXT_CMP` and `CHARS_LAST_CMP`.

## Risks
This rewrite changes panic behavior for empty strings into a boolean result. That behavior is accepted by the lint family but should remain covered by tests and lint documentation expectations.

## Test/Build Signals
Tests should include equality, inequality, escaped char literals, starts/ends chains, non-char operands, and empty-string semantic caveats.
