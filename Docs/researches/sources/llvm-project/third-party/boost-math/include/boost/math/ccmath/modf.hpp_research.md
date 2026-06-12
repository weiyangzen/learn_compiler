# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/modf.hpp

## Purpose
Implements constexpr-compatible `modf` for splitting a floating-point value into integral and fractional parts. Runtime calls are delegated to `std::modf`.

## Important APIs/Data Structures
The main API is `modf(Real x, Real* iptr)`, with `modff` and `modfl` wrappers. Internal helpers are `modf_error_impl`, `modf_nan_impl`, and `modf_impl`. `modf_impl` stores `trunc(x)` through the output pointer and returns `x - *iptr`.

## Control Flow
During constant evaluation, zero and infinities store the input as the integer part and return signed zero, NaNs store and return the NaN, and finite non-special values use `trunc`. At runtime, the standard library overload is selected.

## Dependencies
Includes ccmath config plus `abs`, `isinf`, `isnan`, and `trunc`. Its own implementation is used by other ccmath routines such as `round` and `remainder`.

## Integration Points
Acts as the fractional decomposition primitive for constexpr math. The output-pointer API intentionally matches `<cmath>` so callers can switch between Boost and standard-library paths without adapter code.

## Risks
The pointer must be valid; this header does not guard against null `iptr`. Signed-zero behavior is manually encoded and should be tested on compilers with different floating-point representations.

## Test/Build Signals
Builds only when ccmath is enabled. Tests should compare fractional and integral outputs for positive, negative, zero, infinity, NaN, and large integral-valued inputs.
