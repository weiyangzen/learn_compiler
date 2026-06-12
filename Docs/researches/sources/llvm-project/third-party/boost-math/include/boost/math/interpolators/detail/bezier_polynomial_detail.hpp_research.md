# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/bezier_polynomial_detail.hpp

## Purpose
Implements Bezier polynomial evaluation and differentiation for the public wrapper.

## Important APIs/Data Structures
`bezier_polynomial_imp<RandomAccessContainer>` stores control points and exposes `operator()(t)` and `prime(t)`. The helper `get_bezier_storage` provides thread-local or static scratch containers for de Casteljau workspaces.

## Control Flow
Construction validates the control-point container. Evaluation checks `t in [0,1]`, copies control points to scratch storage, and iteratively blends adjacent points. The derivative path forms derivative control points scaled by polynomial degree and evaluates the derived Bezier curve using fused multiply-add where available.

## Dependencies
Uses `<stdexcept>`, `<iostream>`, `<string>`, and `<limits>`. Direct include scan for this 168-line file: `#include <stdexcept>`, `#include <iostream>`, `#include <string>`, `#include <limits>`

## Integration Points
Instantiated by `bezier_polynomial.hpp`; it relies on point arithmetic supplied by caller point types and keeps temporary storage out of the public wrapper.

## Risks
The implementation writes diagnostics to `std::cerr` before throwing on invalid `t`, which can be noisy in library contexts. Shared scratch storage patterns must be considered for concurrency depending on the actual storage duration.

## Test/Build Signals
Tests should verify endpoint values, linear/quadratic Bezier identities, derivative scaling by degree, and exception behavior for `t < 0` or `t > 1`.
