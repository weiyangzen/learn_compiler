# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/catmull_rom.hpp

## Purpose
Implements Catmull-Rom spline curves for point-like data with chordal, centripetal, or uniform parameterization controlled by `alpha`.

## Important APIs/Data Structures
`catmull_rom<Point, RandomAccessContainer>` stores control points, a knot/parameter vector, and maximum parameter value. Public APIs include `max_parameter()`, `parameter_at_point(i)`, `operator()(s)`, `prime(s)`, and `return_pnts()`.

## Control Flow
Construction validates at least four points and `alpha in [0,1]`, reverses parameter accumulation from the point sequence, normalizes it to start at zero, and rejects nearly duplicate adjacent points. Evaluation finds the active segment with `upper_bound`, handles endpoint extension, and blends local points using Catmull-Rom recursive linear combinations. Derivative evaluation differentiates the same local blending chain component by component.

## Dependencies
Uses `<cmath>`, `<vector>`, `<algorithm>`, `<iterator>`, `<stdexcept>`, `<limits>`, and a local workaround for nonmember `size`. Direct include scan for this 311-line file: `#include <cmath>`, `#include <vector>`, `#include <algorithm>`, `#include <iterator>`, `#include <stdexcept>`, `#include <limits>`

## Integration Points
This header is self-contained in the interpolator include tree and does not use a detail file. It integrates with point types that expose `value_type`, random access by coordinate, and arithmetic assignment.

## Risks
Point type requirements are structural rather than expressed as concepts, so template errors can be verbose. Close or repeated points cause ill conditioning, and derivative code has many component loops that depend on consistent point dimensionality.

## Test/Build Signals
Tests should cover alpha values 0, 0.5, and 1; endpoint queries; derivative sanity; duplicate-point rejection; and point containers such as arrays or small vector types.
