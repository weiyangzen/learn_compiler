# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/barycentric_rational_detail.hpp

## Purpose
Implements the scalar barycentric rational interpolator used by the public wrapper.

## Important APIs/Data Structures
`barycentric_rational_imp<Real>` owns `m_x`, `m_y`, and barycentric weights `m_w`. It provides construction from x/y iterator ranges, `operator()`, `prime`, `eval_with_prime`, and move-out helpers.

## Control Flow
Construction copies input, validates matching lengths, order, finite/non-NaN values, and approximation order. It computes Floater-Hormann weights over local windows. Evaluation detects exact node hits, otherwise accumulates weighted reciprocal terms for numerator and denominator. Derivative evaluation uses related weighted sums and spacing checks to avoid singular or near-singular divisions.

## Dependencies
Uses `<vector>`, `<utility>`, `<algorithm>`, `<string>`, Boost fpclassify, and Boost assert helpers. Direct include scan for this 215-line file: `#include <vector>`, `#include <utility> // for std::move`, `#include <algorithm> // for std::is_sorted`, `#include <string>`, `#include <boost/math/special_functions/fpclassify.hpp>`, `#include <boost/math/tools/assert.hpp>`

## Integration Points
Only the public `barycentric_rational.hpp` should instantiate this detail class directly. It is the numerical core for scalar rational interpolation over nonuniform abscissas.

## Risks
Very close abscissas trigger ill-conditioning and explicit spacing errors. Large approximation order increases weight sensitivity, and exact-node handling must remain consistent between value and derivative paths.

## Test/Build Signals
Unit tests should include unsorted and duplicate x rejection, exact-node evaluation, derivative checks against simple polynomials, and high-order sensitivity cases.
