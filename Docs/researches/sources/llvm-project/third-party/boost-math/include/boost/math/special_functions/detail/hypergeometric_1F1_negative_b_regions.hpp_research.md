# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_negative_b_regions.hpp

## Purpose
This header maps stability regions for `1F1` recurrence when `b < 0`. It returns whether backward recurrence, forward recurrence, or neither is expected to be stable for a given `(a,b,z)`.

## Important APIs/Data Structures
The single API is `hypergeometric_1F1_negative_b_recurrence_region<T>(a,b,z)`, returning `-1` for backward stable, `1` for forward stable, and `0` for no safe recurrence. A large static `double domain[][4]` table stores sampled bounds over an `(a,b)` grid: lower and upper `z` thresholds for recurrence regions.

## Control Flow
The function first handles values below/above the tabulated `a` and `b` ranges with conservative heuristics. For in-range inputs, it locates the four grid corners around `(a,b)`. It computes a conservative lower threshold using adjusted effective coordinates, treats any zero lower corner as a zero lower limit, and returns `-1` if `z` is below that lower limit. It then bilinearly interpolates the upper threshold and returns `1` if `z` exceeds it; otherwise it returns `0`.

## Dependencies
The header has no explicit includes and expects standard math functions, `BOOST_MATH_STD_USING`, and `BOOST_MATH_ASSERT` to be available from the including context.

## Integration Points
This is a predicate for `1F1` dispatch around negative denominator parameters. It informs whether recurrence-based methods in companion headers should be attempted or avoided.

## Risks
The table is empirical and finite. Outside-table behavior uses broad heuristics that are deliberately conservative and may reject usable methods or accept marginal ones. Bilinear interpolation over sharp numerical stability transitions can be inaccurate, so the lower-bound coordinate adjustment is a maintenance-sensitive safeguard.

## Test/Build Signals
Tests should assert return values at known table points, just inside and outside table boundaries, and around interpolated lower/upper thresholds. Randomized high-precision validation should confirm that selected recurrence directions produce accurate values in regions reported as stable.
