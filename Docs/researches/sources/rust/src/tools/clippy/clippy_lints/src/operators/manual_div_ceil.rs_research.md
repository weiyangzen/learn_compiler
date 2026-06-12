# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/manual_div_ceil.rs

## Purpose

Detects manual integer ceiling-division patterns and suggests `.div_ceil()` when the configured MSRV and language features support it.

## Important APIs/Data Structures

`check` recognizes several patterns, including `(x + (y - 1)) / y`, `((y - 1) + x) / y`, `(x + y - 1) / y`, literal divisor differences by one, negative divisor variants, and `next_multiple_of(y) / y`. Helpers include `differ_by_one`, `check_int_ty_and_feature`, `check_literal`, and `build_suggestion`.

## Control Flow

The function first filters to division over integer-like operands and MSRV support. It then pattern-matches the dividend expression and uses `SpanlessEq` or literal difference checks to verify the same divisor. `build_suggestion` preserves integer suffixes where necessary and dereferences reference divisors.

## Dependencies

Depends on Clippy MSRV gates, HIR expression matching, literal parsing, diagnostic items for `next_multiple_of`, `Sugg`, `SpanlessEq`, and type checking.

## Integration Points

Called by `Operators::check_expr` after other arithmetic lints. It uses the `Operators` pass's configured `msrv` field.

## Risks

Patterns are intentionally conservative to avoid changing semantics around signed division, overflow, and divisor evaluation. Suggestions for signed integers depend on the `int_roundings` feature gate.

## Test/Build Signals

Signals include UI tests for all recognized shapes, signed vs unsigned MSRV gates, literal suffix inference, reference divisors, `next_multiple_of`, and nonmatching divisors.
