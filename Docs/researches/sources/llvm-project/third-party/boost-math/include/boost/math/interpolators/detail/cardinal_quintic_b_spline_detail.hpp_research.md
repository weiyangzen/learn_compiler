# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/cardinal_quintic_b_spline_detail.hpp

## Purpose
Implements quintic cardinal B-spline interpolation and its first two derivatives.

## Important APIs/Data Structures
`cardinal_quintic_b_spline_detail<Real>` owns coefficient vector `m_alpha`, origin, spacing, and endpoint derivative pairs. It provides `operator()`, `prime`, and `double_prime`.

## Control Flow
Construction validates samples and assembles a five-diagonal coefficient system with two derivative constraints on each side. Evaluation converts to normalized coordinates, scans the active compact support, and calls Boost's `cardinal_b_spline`, `cardinal_b_spline_prime`, or `cardinal_b_spline_double_prime` for basis terms.

## Dependencies
Uses `<cmath>`, `<vector>`, `<utility>`, and `boost/math/special_functions/cardinal_b_spline.hpp`. Direct include scan for this 241-line file: `#include <cmath>`, `#include <vector>`, `#include <utility>`, `#include <boost/math/special_functions/cardinal_b_spline.hpp>`

## Integration Points
Backs `cardinal_quintic_b_spline.hpp` and integrates with Boost.Math's reusable cardinal B-spline special functions.

## Risks
The banded solve and endpoint derivative inference are the critical correctness points. Higher-degree support widens the boundary-sensitive index range and increases numerical sensitivity.

## Test/Build Signals
Tests should verify exactness for low-degree polynomials, explicit endpoint first/second derivatives, support-window edges, and consistency between numerical and analytical derivatives.
