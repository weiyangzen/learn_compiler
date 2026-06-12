# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/round.hpp

## Purpose
Provides constexpr `round`, `lround`, and `llround` equivalents that round half away from zero and delegate to the standard library at runtime.

## Important APIs/Data Structures
Public APIs include `round`, `roundf`, `roundl`, `lround`, `lroundf`, `lroundl`, `llround`, `llroundf`, and `llroundl`. Internal `round_impl` uses `modf` to inspect the fractional part. `int_round_impl<ReturnType>` validates conversion bounds for integer-returning variants.

## Control Flow
In constant evaluation, floating `round` returns zero, infinity, or NaN unchanged, otherwise rounds. `lround` and `llround` return zero for zero, infinity, and NaN, and otherwise call the checked integer conversion helper. Runtime paths call `std::round`, `std::lround`, or `std::llround`.

## Dependencies
Uses ccmath `abs`, `isinf`, `isnan`, and `modf`, and throws `std::domain_error` when a rounded result cannot fit the requested integer type.

## Integration Points
Used by `next.hpp` to normalize decimal-radix values with hidden guard digits and available as part of the ccmath `<cmath>` replacement set.

## Risks
The constexpr integer variants return zero for infinity/NaN instead of raising the same runtime conditions that some platforms may signal. Overflow checking only tests the upper bound, so lower-bound behavior depends on conversion and should be validated.

## Test/Build Signals
Builds under ccmath. Tests should cover positive/negative half cases, integral inputs, infinities, NaNs, signed zero, and integer conversion overflow boundaries.
