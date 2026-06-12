# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/char_lit_as_u8.rs

## Purpose
This file implements `CHAR_LIT_AS_U8`, warning when a character literal is cast to `u8` and suggesting byte literal syntax for ASCII characters.

## Important APIs/data structures
`check(cx, expr, cast_from_expr, cast_to)` matches `ExprKind::Lit` with `LitKind::Char` and target type `ty::Uint(UintTy::U8)`.

## Control flow
When the pattern matches, the diagnostic notes that `char` is four bytes while `u8` is one byte. If the character is ASCII, it suggests replacing the whole cast with `b'...'` using the original literal snippet. Non-ASCII chars still lint but do not receive the byte-literal suggestion.

## Dependencies
It depends on rustc literal kinds, target type classification, Clippy snippet helpers, and diagnostics.

## Integration points
`casts/mod.rs` calls it for every explicit cast before numeric-only filters, so the target type check in this module is decisive.

## Risks
Non-ASCII characters cannot be represented as single-byte byte literals, so suggestion emission is guarded by `c.is_ascii()`. Snippet fidelity matters for escaped characters.

## Test/build signals
Tests should include ASCII literals, escaped ASCII, non-ASCII chars, non-`u8` targets, and applicability of the byte-literal suggestion.
