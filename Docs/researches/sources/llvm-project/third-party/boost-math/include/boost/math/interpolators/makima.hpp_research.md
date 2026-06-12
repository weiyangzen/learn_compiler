# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/makima.hpp

## Purpose
Builds a modified Akima cubic interpolator by estimating node derivatives and delegating interpolation to cubic Hermite detail.

## Important APIs/Data Structures
`makima<RandomAccessContainer>` constructs from x/y containers plus optional endpoint derivatives, exposes `operator()`, `prime`, stream output, and `push_back(x, y)` for monotone extension.

## Control Flow
Construction requires at least four points, computes adjacent slopes, fills endpoint derivatives when not provided, and uses modified Akima weighting to estimate interior derivatives before constructing `cubic_hermite_detail`. `push_back` appends a monotone x/y pair, marks derivative slots as unknown, and recomputes the affected tail derivatives.

## Dependencies
Includes `<memory>`, `<cmath>`, and `detail/cubic_hermite_detail.hpp`. Direct include scan for this 179-line file: `#include <memory>`, `#include <cmath>`, `#include <boost/math/interpolators/detail/cubic_hermite_detail.hpp>`

## Integration Points
Uses cubic Hermite as the evaluator while providing a shape-oriented derivative-estimation layer. It directly updates the detail object's stored `x_`, `y_`, and `dydx_` members during append.

## Risks
Derivative recomputation in `push_back` mutates detail internals, so changes to cubic Hermite storage can break Makima. Flat or repeated slopes require careful zero-weight handling to avoid NaN derivatives.

## Test/Build Signals
Tests should cover initial construction, endpoint derivative overrides, flat data, append monotonicity rejection, and continuity after repeated `push_back` calls.
