# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/cardinal_cubic_b_spline_detail.hpp

## Purpose
Implements coefficient solving, evaluation, derivatives, and primitives for cardinal cubic B-spline interpolation.

## Important APIs/Data Structures
`cardinal_cubic_b_spline_imp<Real>` owns spline coefficients `m_beta`, origin `m_a`, spacing `m_h`, and endpoint metadata. It provides `operator()`, `prime`, `double_prime`, and antiderivative/primitive-style evaluation.

## Control Flow
Construction validates sample values, assembles a tridiagonal system with endpoint derivative constraints, and solves for B-spline coefficients. Evaluation converts the query to normalized grid coordinates, finds the small compact-support index window with `floor`/`ceil`, and sums cubic basis, derivative, or integrated basis contributions.

## Dependencies
Uses `<limits>`, `<cmath>`, `<vector>`, `<memory>`, Boost constants, Boost fpclassify, and Boost truncation helpers. Direct include scan for this 332-line file: `#include <limits>`, `#include <cmath>`, `#include <vector>`, `#include <memory>`, `#include <boost/math/constants/constants.hpp>`, `#include <boost/math/special_functions/fpclassify.hpp>`, `#include <boost/math/special_functions/trunc.hpp>`

## Integration Points
Backs `cardinal_cubic_b_spline.hpp`; its logic is also closely mirrored by the deprecated cubic B-spline detail header.

## Risks
System assembly is sensitive to short inputs and endpoint derivative assumptions. Basis-window bounds must avoid unsigned underflow near the left endpoint and missed support near the right endpoint.

## Test/Build Signals
Tests should compare interpolated values at nodes, first/second derivative behavior, primitive consistency by differentiating numerically, and rejection of NaN samples.
