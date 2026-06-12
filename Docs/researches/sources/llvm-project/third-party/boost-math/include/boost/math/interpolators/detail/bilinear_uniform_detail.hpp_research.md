# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/bilinear_uniform_detail.hpp

## Purpose
Implements uniform-grid bilinear interpolation over flattened row-major field data.

## Important APIs/Data Structures
`bilinear_uniform_imp<RandomAccessContainer>` stores field data, row and column counts, origin, and spacings. Its main API is `operator()(Real x, Real y)`.

## Control Flow
Construction validates dimensions and positive `dx`/`dy`. Evaluation maps `x` and `y` to fractional grid coordinates using `floor`, checks both coordinate domains, computes the lower-left flattened index, loads the four cell values, and returns the bilinear blend.

## Dependencies
Uses `<stdexcept>`, `<iostream>`, `<string>`, `<limits>`, `<cmath>`, and `<utility>`. Direct include scan for this 138-line file: `#include <stdexcept>`, `#include <iostream>`, `#include <string>`, `#include <limits>`, `#include <cmath>`, `#include <utility>`

## Integration Points
Used only by `bilinear_uniform.hpp` as its numerical implementation. It expects the public wrapper to pass moved data and grid metadata without additional transformation.

## Risks
Boundary queries at the maximum row or column can stress index clamping and neighbor access. Diagnostic writes to `std::cerr` accompany exceptions, and all callers must agree on row-major flattening.

## Test/Build Signals
Tests should validate one-cell and multi-cell grids, boundary coordinates, row/column shape mismatch, nonpositive spacing, and known affine surfaces where bilinear interpolation is exact.
