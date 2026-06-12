# Research: sources/rust/library/compiler-builtins/libm/src/math/tanhf.rs

## Purpose
This file implements the public `f32` hyperbolic tangent. It mirrors the `f64` implementation with `f32` thresholds and `expm1f`.

## Important APIs/Data Structures
The public API is `pub fn tanhf(mut x: f32) -> f32`. It uses raw `u32` magnitude bits, sign restoration, and sibling `expm1f`.

## Control Flow
The function clears the sign bit to work with `|x|`. For `|x| > log(3)/2`, it saturates to `1 + 0/x` when `|x| > 10`, otherwise uses `1 - 2/(expm1f(2x)+2)`. The middle range uses `t/(t+2)` with `t = expm1f(2x)`. Normal small values use `-expm1f(-2x)/(expm1f(-2x)+2)`. Subnormals force evaluation with `x*x` and return `x`.

## Dependencies
It depends on `super::expm1f` and `force_eval!`.

## Integration Points
This is the exported `f32` tanh front end. It follows the same mathematical decomposition as `tanh.rs` but with single-precision constants.

## Risks
The branch `1 + 0/x` encodes NaN/saturation behavior subtly. Threshold bit constants must remain aligned with the intended logarithmic boundaries.

## Test/Build Signals
No local tests are present. Use libm `tanhf` conformance tests for special values, sign preservation, subnormal underflow signaling, and accuracy around branch thresholds.
