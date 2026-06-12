# Research: sources/rust/library/compiler-builtins/libm/src/math/remquof.rs

## Purpose
Implements f32 `remquof`, returning remainder and quotient bits.

## Important APIs/Data Structures
Public API is `remquof(x: f32, y: f32) -> (f32, i32)`. It uses u32 bit-level significand normalization and division.

## Control Flow
Special cases handle zero divisor, NaN, infinite dividend, and zero dividend. Normal/subnormal operands are normalized, a shift-subtract division computes quotient and remainder, the result is rescaled, nearest-even correction is applied, quotient sign is restored, and the signed remainder is returned.

## Dependencies
No explicit imports.

## Integration Points
Used by `remainderf.rs`; exported by `mod.rs`.

## Risks
The quotient correction branch uses plain `q += 1`; unlike f64 it has no wrapping note. Tie comparisons depend on exact f32 arithmetic after rescaling.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
