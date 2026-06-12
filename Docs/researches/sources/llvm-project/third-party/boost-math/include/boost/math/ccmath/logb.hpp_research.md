# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/logb.hpp

## Purpose
Provides `boost::math::ccmath::logb` and `logbf`/`logbl` wrappers with constexpr behavior for C++17 and later. It mirrors `std::logb`, returning the unbiased exponent of a floating-point value, while falling back to the standard library outside constant evaluation.

## Important APIs/Data Structures
The public API is `logb(Real)`, the integral overload returning `double`, and the float/long-double suffixed overloads. The internal `detail::logb_impl` calls `frexp` and subtracts one from the returned exponent because `frexp` normalizes into `[0.5, 1)` while `logb` normalizes into `[1, radix)`.

## Control Flow
For constant evaluation, the wrapper handles zero, infinity, and NaN before calling `logb_impl`. For runtime evaluation it imports `std::logb` and dispatches there. Integral arguments are converted to `double`.

## Dependencies
Depends on ccmath configuration, `frexp`, `isinf`, `isnan`, and `abs`, plus `std::numeric_limits` through the included configuration chain.

## Integration Points
Used by constexpr math code that needs exponent extraction without relying on non-constexpr `<cmath>`. It is part of the `boost::math::ccmath` replacement layer and integrates with other ccmath primitives through `frexp`.

## Risks
Correctness depends on the local constexpr `frexp` implementation. The `BOOST_MATH_IS_CONSTANT_EVALUATED(arg)` macro controls the split between Boost and `std::logb`, so compiler support and macro behavior affect which path is tested.

## Test/Build Signals
Builds only when `BOOST_MATH_NO_CCMATH` is not defined. Useful tests include zero, signed zero, infinities, NaN propagation, powers of the radix, subnormals, and parity against `std::logb` at runtime.
