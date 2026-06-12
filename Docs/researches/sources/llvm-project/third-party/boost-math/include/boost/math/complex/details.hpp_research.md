# Research: sources/llvm-project/third-party/boost-math/include/boost/math/complex/details.hpp

## Purpose
Provides shared support helpers for the deprecated Boost.Math complex inverse trigonometric and hyperbolic functions.

## Important APIs/Data Structures
Defines `mult_minus_one`, `mult_i`, `mult_minus_i`, `safe_max`, and `safe_min`. The multiplication helpers preserve NaNs while changing signs. `safe_max` and `safe_min` compute thresholds based on square roots of numeric limits, with long-double overloads using double limits to avoid poor long-double `sqrt` behavior on some platforms.

## Control Flow
The helpers are straight-line functions. `mult_minus_one` conditionally avoids sign changes for NaNs. `safe_max` divides a square-rooted maximum by a scale factor; `safe_min` multiplies a square-rooted minimum by a scale factor.

## Dependencies
Includes `<cmath>`, `<complex>`, `<limits>`, Boost sign helpers, floating classification, and constants.

## Integration Points
Included by all complex inverse-function headers. It centralizes complex rotation and safe-range thresholds used by `asin`, `acos`, and `atanh`.

## Risks
The long-double threshold workaround intentionally sacrifices type-specific limits for portability. Sign-preserving NaN handling is important for downstream branch-cut behavior.

## Test/Build Signals
Compile tests should include all complex headers. Unit tests should validate `mult_i`/`mult_minus_i` sign behavior with finite values and NaNs, plus threshold sanity for float, double, and long double.
