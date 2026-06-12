# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/cardinal_b_spline.hpp

## Purpose
This header implements centered and forward cardinal B-splines and their first and second derivatives for compile-time degree `n`.

## Important APIs/Data Structures
- Public APIs: `cardinal_b_spline<n>(Real x)`, `cardinal_b_spline_prime<n>(Real x)`, `cardinal_b_spline_double_prime<n>(Real x)`, and `forward_cardinal_b_spline<n>(Real x)`.
- Detail helper: `detail::B1(Real x)` implements the degree-one triangular spline.
- Uses fixed-size `std::array<Real, n>` work arrays for recurrence.

## Control Flow
All centered splines use symmetry for negative `x`. Degree zero and one have explicit piecewise definitions. Higher degrees reject points outside compact support, initialize an array from shifted `B1` samples, and apply recurrence until the requested spline value or derivative stencil is obtained. First derivatives stop one recurrence step early and return `v[1] - v[0]`; second derivatives stop two steps early and return `v[2] - 2*v[1] + v[0]`. The forward spline shifts the centered spline by `(n+1)/2`.

## Dependencies
Direct dependencies are `<array>`, `<cmath>`, `<limits>`, and `<type_traits>`. No other Boost headers are required.

## Integration Points
This header is a standalone numerical primitive under `boost::math`. It can feed interpolation, approximation, or wavelet code that needs compactly supported spline basis functions.

## Risks
Integral `Real` types are rejected, but unusual numeric types must support comparisons, arithmetic, and array storage. Degree zero derivative behavior intentionally returns infinity at the discontinuity. Boundary equality uses exact floating-point comparisons, so behavior at support edges and knots can be sensitive to representation.

## Test/Build Signals
Tests should cover degrees 0, 1, 2, and higher; symmetry and derivative parity; support boundary values; knot/discontinuity behavior; partition-like sanity checks; and `static_assert` failures for integral `Real` and invalid second derivative degree.
