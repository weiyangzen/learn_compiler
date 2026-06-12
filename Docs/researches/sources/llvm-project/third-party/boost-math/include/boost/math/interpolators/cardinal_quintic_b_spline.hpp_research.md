# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/cardinal_quintic_b_spline.hpp

## Purpose
Exposes the quintic cardinal B-spline interpolator for uniformly spaced samples with optional first- and second-derivative boundary constraints.

## Important APIs/Data Structures
`cardinal_quintic_b_spline<Real>` accepts iterator ranges or containers, optional endpoint derivative pairs, `x0`, and `dx`. It forwards `operator()`, `prime`, and `double_prime` to `cardinal_quintic_b_spline_detail<Real>`.

## Control Flow
Construction moves data and boundary derivative pairs into the detail solver. The detail implementation assembles a pentadiagonal-like system, solves coefficients, and evaluates quintic basis values and derivatives near the query.

## Dependencies
Includes `<memory>`, `<limits>`, and `detail/cardinal_quintic_b_spline_detail.hpp`. Direct include scan for this 63-line file: `#include <memory>`, `#include <limits>`, `#include <boost/math/interpolators/detail/cardinal_quintic_b_spline_detail.hpp>`

## Integration Points
This is the public uniform quintic B-spline endpoint and connects directly to Boost.Math's cardinal B-spline special functions through its detail implementation.

## Risks
NaN endpoint derivative defaults imply automatic boundary handling. The higher-order solve is more sensitive to bad input length, bad spacing, or inconsistent endpoint derivatives.

## Test/Build Signals
Tests should verify value, first derivative, and second derivative continuity; exercise explicit and default endpoint derivative pairs; and compile with several real precisions.
