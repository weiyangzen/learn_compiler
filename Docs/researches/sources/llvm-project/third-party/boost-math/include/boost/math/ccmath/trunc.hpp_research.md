# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/trunc.hpp

## Purpose
Implements constexpr-compatible `trunc`, removing the fractional component by rounding toward zero.

## Important APIs/Data Structures
Public APIs are `trunc(Real)`, integral `trunc(Z)` returning `double`, and `truncf`/`truncl`. Internal `detail::trunc_impl` selects `floor` for positive values and `ceil` for non-positive values.

## Control Flow
In constant evaluation, zero, infinity, and NaN return unchanged; other inputs call `trunc_impl`. At runtime, `std::trunc` is imported and called.

## Dependencies
Uses ccmath config, `abs`, `isinf`, `isnan`, `floor`, and `ceil`.

## Integration Points
Feeds `modf`, which in turn feeds `round` and `remainder`. It is a basic ccmath building block for floating decomposition.

## Risks
Correctness depends on ccmath `floor` and `ceil`. Signed zero preservation is handled through the early zero branch and should not be regressed.

## Test/Build Signals
Builds only with ccmath. Tests should cover positive and negative fractional values, already-integral values, signed zero, infinities, NaNs, and integral overload conversion.
