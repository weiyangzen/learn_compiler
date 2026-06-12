# Research: sources/rust-clippy/clippy_lints/src/casts/cast_abs_to_unsigned.rs

## Purpose

`cast_abs_to_unsigned.rs` implements `CAST_ABS_TO_UNSIGNED`, replacing `x.abs() as unsigned` with `x.unsigned_abs()` where supported.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, cast_from, cast_to, msrv)`. It inspects integer signedness, method-call name `abs`, receiver snippets, and `msrvs::UNSIGNED_ABS`.

## Control Flow

`check` requires a signed integer source, unsigned integer target, and a zero-argument `.abs()` method call. If source and target widths match, the whole cast is replaced. If widths differ, only the `.abs()` call is replaced so the outer cast remains available for type conversion.

## Dependencies

Dependencies include Clippy diagnostics, MSRV helpers, `Sugg`, symbols, rustc HIR expressions, type APIs, and the parent lint constant.

## Integration Points

This module is called from the numeric branch of `Casts::check_expr` after confirming both source and target are numeric.

## Risks

Risks include MSRV availability and width mismatch. The implementation intentionally keeps the cast when `unsigned_abs()` returns a different unsigned type than the original target.

## Test/Build Signals

Build signals are successful integration with casts and MSRV constants. Tests should cover matching widths, differing widths, non-`abs` methods, signed-to-signed casts, unsigned sources, and MSRV below `UNSIGNED_ABS`.
