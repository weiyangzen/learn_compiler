# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/scalbn.hpp

## Purpose
Implements constexpr-compatible `scalbn`, multiplying a value by `FLT_RADIX` to an integer exponent. Runtime behavior delegates to `std::scalbn`.

## Important APIs/Data Structures
Public APIs are `scalbn(Real, int)`, the integral overload returning `double`, `scalbnf`, and `scalbnl`. Internal `detail::scalbn_impl` performs repeated multiplication or division by `FLT_RADIX`.

## Control Flow
The constexpr branch returns zero, infinity, and NaN unchanged, otherwise calls the loop-based implementation. The runtime branch imports and calls `std::scalbn`.

## Dependencies
Depends on ccmath config, `<cfloat>`, `abs`, `isinf`, and `isnan`.

## Integration Points
Provides radix scaling for other ccmath headers including `next.hpp` and `scalbln.hpp`. The implementation intentionally stays simple and constexpr-friendly.

## Risks
Looping by exponent magnitude can make large constexpr exponents slow. Because scaling is iterative, intermediate overflow/underflow behavior can matter for extreme values.

## Test/Build Signals
Builds when ccmath is enabled. Tests should compare against `std::scalbn` for normal, subnormal, zero, infinite, NaN, positive exponent, and negative exponent inputs.
