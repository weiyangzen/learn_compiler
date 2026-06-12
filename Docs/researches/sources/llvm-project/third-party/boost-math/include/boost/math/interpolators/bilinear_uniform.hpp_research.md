# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/bilinear_uniform.hpp

## Purpose
Defines the public wrapper for bilinear interpolation on a uniformly spaced rectangular grid.

## Important APIs/Data Structures
`bilinear_uniform<RandomAccessContainer>` uses the container value type as `Real`, constructs from flattened field data, row/column counts, origin, and spacings, and delegates `operator()(x, y)` to the detail implementation.

## Control Flow
The constructor passes the grid metadata and data container to `detail::bilinear_uniform_imp`. Evaluation delegates to code that maps coordinates to cell indices, checks domain bounds, and blends four neighboring cell values.

## Dependencies
Includes `<utility>`, `<memory>`, and `detail/bilinear_uniform_detail.hpp`. Direct include scan for this 55-line file: `#include <utility>`, `#include <memory>`, `#include <boost/math/interpolators/detail/bilinear_uniform_detail.hpp>`

## Integration Points
This is the user-facing include for uniform-grid interpolation. It integrates with callers that store grids in row-major random-access containers.

## Risks
The flattened data shape must match rows and columns, and `dx`/`dy` must be positive. Boundary indexing and row-major assumptions are the main interoperability hazards.

## Test/Build Signals
Tests should cover grid corners, edge coordinates, interior bilinear blends, invalid dimensions, negative or zero spacing, and out-of-bounds exceptions.
