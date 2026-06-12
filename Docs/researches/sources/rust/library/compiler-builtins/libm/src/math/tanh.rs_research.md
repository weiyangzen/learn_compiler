# Research: sources/rust/library/compiler-builtins/libm/src/math/tanh.rs

## Purpose
This file implements the public `f64` hyperbolic tangent. It uses branch-specific formulas around `expm1` to preserve accuracy and avoid overflow.

## Important APIs/Data Structures
The public API is `pub fn tanh(mut x: f64) -> f64`. It depends on sibling `expm1`. Raw `u64` bits are used to extract sign and magnitude.

## Control Flow
The function strips the sign, computes on `|x|`, and reapplies the sign at the end. For large values above about `log(3)/2`, it either saturates near one for `|x| > 20` or uses `1 - 2/(expm1(2x)+2)`. A middle range uses `expm1(2x)/(expm1(2x)+2)`. Smaller normal values use `-expm1(-2x)/(expm1(-2x)+2)`. Subnormals force evaluation and return `x`.

## Dependencies
It depends only on `super::expm1` and `force_eval!`.

## Integration Points
This is the `f64` `tanh` implementation exported by the math module. It relies on `expm1` accuracy for small-to-medium arguments.

## Risks
Bit masks and threshold constants control both accuracy and exception behavior. The large branch intentionally avoids overflow, so replacing it with direct exponentials would be risky.

## Test/Build Signals
No local tests are present. Expected validation includes odd symmetry, subnormal behavior, NaN propagation, saturation near one, and accuracy around both thresholds.
