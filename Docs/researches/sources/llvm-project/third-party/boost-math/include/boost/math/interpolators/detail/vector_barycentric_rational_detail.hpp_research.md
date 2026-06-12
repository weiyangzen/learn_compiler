# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/vector_barycentric_rational_detail.hpp

## Purpose
Implements vector-valued barycentric rational interpolation over scalar time nodes.

## Important APIs/Data Structures
`vector_barycentric_rational_imp<TimeContainer, SpaceContainer>` derives `Real` from the time container and `Point` from the space container. It stores times, points, weights, and exposes `operator()(t)`, `prime(t)`, and `eval_with_prime(t)`.

## Control Flow
Construction validates matching time/point lengths, sorted finite times, and approximation order, then computes barycentric weights. Evaluation detects exact time-node hits, otherwise accumulates scalar barycentric factors while applying them to point arithmetic. Derivative evaluation forms both value and derivative point accumulations.

## Dependencies
Uses `<cmath>`, `<vector>`, `<utility>`, `<limits>`, `<algorithm>`, and Boost assert helpers. Direct include scan for this 196-line file: `#include <cmath>`, `#include <vector>`, `#include <utility> // for std::move`, `#include <limits>`, `#include <algorithm>`, `#include <boost/math/tools/assert.hpp>`

## Integration Points
Backs the public `vector_barycentric_rational.hpp` wrapper for trajectories or parametric curves where samples are vector-like points.

## Risks
Point type arithmetic requirements are implicit. Exact-node derivative handling for vector values is more delicate than scalar value interpolation, and close time nodes can produce ill-conditioned weights.

## Test/Build Signals
Tests should use simple vector point types, exact-node queries, derivative checks on polynomial parametric curves, invalid time ordering, and mismatched container lengths.
