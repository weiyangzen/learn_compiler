# Research: sources/rust-clippy/clippy_lints/src/casts/char_lit_as_u8.rs

## Purpose

`char_lit_as_u8.rs` implements `CHAR_LIT_AS_U8`, warning when a character literal is cast to `u8` and may be clearer as a byte literal.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, cast_to)`. It inspects `ExprKind::Lit`, `LitKind::Char`, and the target type.

## Control Flow

`check` recognizes character literals cast to `u8`. For ASCII characters it can suggest an equivalent byte literal; for non-ASCII characters it warns because the cast truncates the Unicode scalar value.

## Dependencies

Dependencies include Clippy diagnostics and source/suggestion helpers, rustc HIR expression and literal types, rustc type APIs, and the parent lint constant.

## Integration Points

This module is called early in the casts dispatcher for every explicit cast expression, before numeric-specific lints.

## Risks

Risks include escaping byte-literal syntax correctly and distinguishing ASCII from non-ASCII behavior. The lint is intentionally narrow to literal characters.

## Test/Build Signals

Build signals are successful compilation with rustc literal APIs. Tests should cover ASCII chars, escaped chars, non-ASCII chars, casts to non-`u8` types, and macro-expanded literals.
