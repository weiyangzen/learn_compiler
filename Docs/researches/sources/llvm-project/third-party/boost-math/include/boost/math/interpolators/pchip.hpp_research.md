# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/pchip.hpp

## Purpose
Builds a monotone piecewise cubic Hermite interpolator using PCHIP derivative selection.

## Important APIs/Data Structures
`pchip<RandomAccessContainer>` constructs from x/y containers plus optional endpoint derivatives, exposes `operator()`, `prime`, stream output, and `push_back(x, y)`.

## Control Flow
Construction validates at least four points, computes interval slopes, applies PCHIP rules that zero derivatives across sign changes or flat intervals, and creates a `cubic_hermite_detail` evaluator. Appending enforces increasing x, adds a NaN derivative placeholder, and recomputes the final derivatives from the newest slopes.

## Dependencies
Includes `<sstream>`, `<memory>`, and `detail/cubic_hermite_detail.hpp`. Direct include scan for this 132-line file: `#include <sstream>`, `#include <memory>`, `#include <boost/math/interpolators/detail/cubic_hermite_detail.hpp>`

## Integration Points
Like Makima, PCHIP is a derivative-estimation front end over cubic Hermite detail and reaches into the detail object's stored containers during `push_back`.

## Risks
Monotonicity preservation depends on exact slope sign logic and endpoint derivative formulas. Internal-member coupling with cubic Hermite detail is a maintenance risk.

## Test/Build Signals
Tests should include monotone data, data with local extrema, flat intervals, append behavior, endpoint overrides, and verification that interpolation does not overshoot monotone samples.
