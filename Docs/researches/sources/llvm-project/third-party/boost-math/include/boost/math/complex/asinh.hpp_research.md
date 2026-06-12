# Research: sources/llvm-project/third-party/boost-math/include/boost/math/complex/asinh.hpp

## Purpose
Implements deprecated complex `asinh` using the relationship `asinh(z) = i * asin(-i z)`.

## Important APIs/Data Structures
The public API is `asinh(const std::complex<T>&)`. It relies on detail helpers `mult_minus_i` and `mult_i` to rotate the input and output in the complex plane.

## Control Flow
There is a single expression: multiply the input by `-i`, pass it to `boost::math::asin`, then multiply the result by `i`.

## Dependencies
Includes `complex/details.hpp` and `complex/asin.hpp`.

## Integration Points
Exposed by the aggregate complex header and delegates all numeric branch handling to `asin`.

## Risks
Any branch-cut, NaN, infinity, or signed-zero behavior depends on the correctness of `asin` plus the sign-preserving detail multiplication helpers.

## Test/Build Signals
Tests should compare against `std::asinh` where available and include values crossing branch cuts, pure imaginary inputs, signed zeros, infinities, and NaNs.
