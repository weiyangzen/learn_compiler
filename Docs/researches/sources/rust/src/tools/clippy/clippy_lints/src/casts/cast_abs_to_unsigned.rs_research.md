# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_abs_to_unsigned.rs

## Purpose
This file implements `CAST_ABS_TO_UNSIGNED`, detecting signed integer `.abs()` results cast to unsigned types and suggesting `.unsigned_abs()`.

## Important APIs/data structures
`check(cx, expr, cast_expr, cast_from, cast_to, msrv)` uses method-call matching, numeric type predicates, MSRV checks, `Sugg`, and Clippy symbol names.

## Control flow
The check runs only for numeric casts. It requires the operand to be a zero-argument method call named `abs`, the source type to be a signed integer, the target to be an unsigned integer of the corresponding width, and the configured MSRV to support `unsigned_abs`. It then suggests replacing the whole cast with `receiver.unsigned_abs()`.

## Dependencies
It depends on rustc type predicates, HIR method-call syntax, Clippy MSRV support, snippets via `Sugg`, and diagnostics.

## Integration points
`casts/mod.rs` calls it after confirming both source and target are numeric. It shares integer-width helper assumptions with other cast lints but has its own method-specific pattern.

## Risks
The lint intentionally targets the panic-prone `MIN.abs()` pattern. It must avoid non-integer or mismatched-width conversions where `unsigned_abs` either is unavailable or changes type expectations.

## Test/build signals
Tests should include all signed integer widths, mismatched target widths, non-integer `abs` methods, MSRV gating, parenthesized receivers, and machine-applicable suggestions.
