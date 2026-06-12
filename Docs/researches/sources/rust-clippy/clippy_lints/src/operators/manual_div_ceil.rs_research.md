# Research: sources/rust-clippy/clippy_lints/src/operators/manual_div_ceil.rs

## Purpose
Recognizes common manual implementations of integer ceiling division and suggests `.div_ceil()`.

## Important APIs/Data Structures
`check` is the entry point. Helpers include `differ_by_one`, `check_int_ty`, `check_int_ty_and_feature`, `check_literal`, and `build_suggestion`.

## Control Flow
The lint only runs on division when operand types and MSRV support permit `div_ceil`. It matches forms like `(x + (y - 1)) / y`, `(x + y - 1) / y`, `next_multiple_of(y) / y`, and signed negative variants, then builds a receiver method call.

## Dependencies
Uses MSRV gates, `SpanlessEq`, `MaybeDef`, `MaybeQPath`, `Sugg`, literal analysis, type inspection, and rustc feature checks for signed integer roundings.

## Integration Points
Called from `operators/mod.rs` with the configured MSRV and emits `MANUAL_DIV_CEIL`.

## Risks
Patterns are syntax-specific and can miss equivalent code. Unsuffixed literal handling must preserve type inference in suggestions.

## Test/Build Signals
Tests should cover all matched syntactic forms, signed feature gating, unsigned support, references on the divisor, unsuffixed literals, and MSRV boundaries.
