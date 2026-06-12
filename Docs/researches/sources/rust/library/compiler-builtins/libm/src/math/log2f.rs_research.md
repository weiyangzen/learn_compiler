# Research: sources/rust/library/compiler-builtins/libm/src/math/log2f.rs

## Purpose
Implements f32 base-2 logarithm.

## Important APIs/Data Structures
Public API is `log2f(x: f32) -> f32`. Constants `IVLN2HI`, `IVLN2LO`, and `LG1..LG4` provide split conversion and polynomial terms.

## Control Flow
The function handles zero, negative, subnormal, infinity, NaN, and one. It reduces the mantissa, computes a polynomial correction, splits `hi` by masking low bits, then combines the converted log and exponent `k`.

## Dependencies
No explicit imports.

## Integration Points
Exported by `mod.rs` as `log2f`.

## Risks
Single-precision high/low splitting and exact bit thresholds are accuracy-critical. Domain signaling relies on arithmetic exceptional results.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` applies.
