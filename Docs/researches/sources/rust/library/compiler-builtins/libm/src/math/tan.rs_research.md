# Research: sources/rust/library/compiler-builtins/libm/src/math/tan.rs

## Purpose
This file implements the public `f64` tangent function in radians, ported from fdlibm/FreeBSD style argument reduction and kernel evaluation.

## Important APIs/Data Structures
The public API is `pub fn tan(x: f64) -> f64`. It depends on `k_tan` for the reduced interval `[-pi/4, pi/4]` and `rem_pio2` for argument reduction. It uses raw exponent bits to classify magnitude.

## Control Flow
For `|x| <= pi/4`, very tiny values return `x` after a forced evaluation to model inexact/underflow behavior, while other values call `k_tan(x, 0.0, 0)`. Infinities and NaNs return `x - x`. Larger finite values are reduced by `rem_pio2`, then `k_tan(y0, y1, n & 1)` selects tangent or reciprocal-tangent behavior.

## Dependencies
The implementation depends on sibling `k_tan`, `rem_pio2`, and the `force_eval!` macro. It uses only `f64`/`f32` bit operations otherwise.

## Integration Points
This is the exported `tan` implementation used by the `libm` math module. Its branch thresholds and quadrant flag must match the kernel's contract.

## Risks
Correctness depends on exact bit thresholds and argument reduction accuracy. The tiny-value branch intentionally triggers side effects in C-like environments, but Rust does not fully model floating exceptions.

## Test/Build Signals
No local unit tests are present. Validation should come from libm conformance tests comparing special cases, tiny inputs, reduced interval accuracy, and large argument reduction.
