# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/cardinal_cubic_b_spline.hpp

## Purpose
Exposes the cardinal cubic B-spline interpolator over equally spaced samples.

## Important APIs/Data Structures
`cardinal_cubic_b_spline<Real>` constructs from bidirectional sample iterators, left/right endpoint derivatives, an initial abscissa, and step size. It provides value, first derivative, second derivative, and primitive evaluation through the detail implementation.

## Control Flow
Construction forwards the sample range and boundary derivatives to `detail::cardinal_cubic_b_spline_imp<Real>`. Runtime calls delegate to the implementation, which solves for spline coefficients and evaluates only nearby basis functions.

## Dependencies
Includes `detail/cardinal_cubic_b_spline_detail.hpp`. Direct include scan for this 88-line file: `#include <boost/math/interpolators/detail/cardinal_cubic_b_spline_detail.hpp>`

## Integration Points
This header is the non-deprecated public cardinal cubic B-spline API for Boost.Math clients with uniformly spaced samples.

## Risks
Endpoint derivative choices affect the solved coefficient system. The detail layer rejects NaNs and requires a positive step; extrapolation behavior depends on the implementation's finite support handling.

## Test/Build Signals
Tests should instantiate from bidirectional iterators, compare node reproduction, verify derivative continuity, and check primitive behavior against simple polynomials or constants.
