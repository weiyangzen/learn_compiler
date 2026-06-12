# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/bezier_polynomial.hpp

## Purpose
Provides the public Bezier polynomial wrapper for vector-valued control points.

## Important APIs/Data Structures
`bezier_polynomial<RandomAccessContainer>` derives `Point`, `Real`, and `Z` from the container, constructs from a control-point container, and exposes `operator()(Real t)` plus `prime(Real t)`.

## Control Flow
Construction moves control points into `detail::bezier_polynomial_imp`. Evaluation and derivative requests delegate to the implementation, which performs interval checks and de Casteljau-style workspace calculations.

## Dependencies
Includes `<memory>` and `detail/bezier_polynomial_detail.hpp`. Direct include scan for this 61-line file: `#include <memory>`, `#include <boost/math/interpolators/detail/bezier_polynomial_detail.hpp>`

## Integration Points
Serves as the public include for Bezier curves whose point type supports arithmetic and indexing. The implementation detail owns temporary-storage handling and polynomial evaluation.

## Risks
The template assumes the point type exposes `value_type` and arithmetic operations. Querying outside `t in [0,1]` is rejected by the implementation, so callers needing extrapolation must handle it externally.

## Test/Build Signals
Build tests should instantiate with `std::vector<std::array<Real, N>>`-like point containers. Runtime tests should check endpoint interpolation, derivative endpoint formulas, and rejection outside the unit interval.
