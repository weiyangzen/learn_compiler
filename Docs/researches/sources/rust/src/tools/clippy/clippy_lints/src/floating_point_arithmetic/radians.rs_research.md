# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/radians.rs

## Purpose
Detects manual degree/radian conversions like `x * 180.0 / PI` and `x * PI / 180.0`, suggesting `.to_degrees()` or `.to_radians()`.

## Important APIs/Data Structures
`check` matches division whose left side is multiplication, then evaluates the multiplier and divisor constants as `f32` or `f64`.

## Control Flow
If the divisor is `PI` and multiplier is `180`, it suggests `x.to_degrees()`. If the divisor is `180` and multiplier is `PI`, it suggests `x.to_radians()`. Unsuffixed float literal receivers get `_f64` or `0_f64` suffix handling to make method calls valid.

## Dependencies
Uses `ConstEvalCtxt`, `Sugg`, rustc HIR binary/literal expressions, standard float constants, and `SUBOPTIMAL_FLOPS`.

## Integration Points
Called by the floating-point dispatcher for non-method expressions even when other std-gated checks are skipped.

## Risks
Only exact constants are recognized; comments note near-constant ratios are not handled. Unsuffixed literal formatting must preserve parseability.

## Test/Build Signals
Tests should cover degrees and radians forms, `f32`/`f64`, unsuffixed literals ending with `.`, nonliteral receivers, near-but-not-exact constants, and parentheses in suggestions.
