# Research: sources/rust/library/compiler-builtins/libm/src/math/approx/hypot.rs

## Purpose

Implements an approximate but careful `f64` hypotenuse helper for `sqrt(x*x + y*y)` without avoidable overflow or underflow.

## Important APIs/Data Structures

`hypot(x, y) -> f64` and helper `sq(x) -> (hi, lo)`; `SPLIT` supports Dekker-style square splitting.

## Control Flow

The routine orders magnitudes, handles NaN/infinity/zero and huge exponent gaps, rescales very large or tiny operands, computes high/low square parts, and takes the square root of the compensated sum.

## Dependencies

Depends on `super::sqrt` and IEEE-754 bit inspection.

## Integration Points

Used by approximate math users as a smaller alternative to the main `hypot` implementation.

## Risks

Correct special-case ordering matters for `hypot(inf, nan)`; scaling thresholds and split-square compensation determine numerical robustness.

## Test/Build Signals

No local tests are present; build plus comparisons around infinities, zeros, subnormals, and large exponent gaps are the useful signals.
