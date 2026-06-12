# Research: sources/rust-clippy/clippy_lints/src/casts/cast_sign_loss.rs

## Purpose

`cast_sign_loss.rs` implements `CAST_SIGN_LOSS`, warning on casts that may discard a negative sign.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_op, cast_from, cast_to, msrv)`. Important helpers are `should_lint`, `expr_sign`, `pow_call_result_sign`, `expr_muldiv_sign`, `expr_add_sign`, and expression peeling helpers. The internal `Sign` enum records zero-or-positive, negative, or uncertain values.

## Control Flow

`should_lint` handles signed-to-unsigned integer casts and float-to-unsigned integer casts. For signed integers it suppresses lints when constant evaluation, known nonnegative methods, `pow` parity, multiplication/division reasoning, or additive reasoning proves the value cannot be negative. If linting, `check` may suggest `.cast_signed()` or `.cast_unsigned()` when the MSRV supports explicit integer sign casts.

## Dependencies

Dependencies include Clippy const evaluation, diagnostics, MSRV helpers, suggestions, expression visitors, method-chain utilities, sign extension, symbols, rustc HIR binary and method expressions, type APIs, and casts `utils`.

## Integration Points

This module is called from `Casts::check_expr` for numeric-to-numeric casts after wrap and precision checks.

## Risks

Risks include conservative symbolic sign analysis and overflow behavior. Some methods are intentionally excluded if overflow can produce negative values. The analysis ignores closures during traversal and can still report uncertain but actually nonnegative expressions.

## Test/Build Signals

Build signals are successful compilation of expression visitors and const-eval helpers. Tests should cover constants, unsigned values, `abs`-like methods, `pow` even/odd cases, multiplication and addition reasoning, unwrap chains, float-to-unsigned casts, and MSRV-gated sign-cast suggestions.
