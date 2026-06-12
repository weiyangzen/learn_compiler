# Research: sources/rust/library/compiler-builtins/libm/src/math/log.rs

## Purpose
Implements f64 natural logarithm using fdlibm argument reduction and polynomial approximation.

## Important APIs/Data Structures
Public API is `log(x: f64) -> f64`. Constants `LN2_HI`, `LN2_LO`, and `LG1..LG7` encode split `ln2` and Remez coefficients.

## Control Flow
The function handles zero, negative, subnormal, infinity, NaN, and one. It scales subnormals, reduces the mantissa into `[sqrt(2)/2, sqrt(2)]`, evaluates the `s=f/(2+f)` polynomial, and recombines with `k*ln2`.

## Dependencies
No imports beyond local bit operations and `force_eval` macro availability from `mod.rs`.

## Integration Points
Exported by `mod.rs`; used by Bessel, gamma, and other math functions.

## Risks
Correctness depends on exact high-word manipulation and split constants. Domain signaling uses arithmetic forms such as `-1/(x*x)` and `(x-x)/0`.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
