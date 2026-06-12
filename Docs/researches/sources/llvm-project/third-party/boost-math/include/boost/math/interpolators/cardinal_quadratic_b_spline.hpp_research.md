# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/cardinal_quadratic_b_spline.hpp

## Purpose
Provides a public wrapper for quadratic cardinal B-spline interpolation on uniformly spaced data.

## Important APIs/Data Structures
`cardinal_quadratic_b_spline<Real>` constructs from an iterator range plus optional left/right endpoint derivatives, start point, and step size. It exposes value and derivative operations by forwarding to `cardinal_quadratic_b_spline_detail<Real>`.

## Control Flow
The wrapper builds the detail object in a `std::shared_ptr`. The detail object solves an endpoint-augmented coefficient system and evaluates compactly supported quadratic basis terms near the query point.

## Dependencies
Includes `<memory>` and `detail/cardinal_quadratic_b_spline_detail.hpp`. Direct include scan for this 58-line file: `#include <memory>`, `#include <boost/math/interpolators/detail/cardinal_quadratic_b_spline_detail.hpp>`

## Integration Points
This public header is used by consumers needing a lower-degree uniformly spaced spline than cubic or quintic variants.

## Risks
Boundary derivative defaults and short input ranges can strongly affect the coefficient solve. Since the wrapper is thin, validation errors surface from the detail class.

## Test/Build Signals
Build tests should instantiate iterator and container combinations. Numerical tests should cover interpolation at grid points, derivative values, small sample counts, and invalid step sizes.
