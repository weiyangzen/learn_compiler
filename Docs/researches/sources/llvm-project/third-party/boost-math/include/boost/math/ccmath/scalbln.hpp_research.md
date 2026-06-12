# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/scalbln.hpp

## Purpose
Provides constexpr-compatible `scalbln`, scaling a floating-point value by `FLT_RADIX` raised to a `long` exponent.

## Important APIs/Data Structures
The public APIs are `scalbln(Real, long)`, the integral overload returning `double`, and `scalblnf`/`scalblnl`. It reuses `detail::scalbn_impl` from `scalbn.hpp` rather than defining a separate implementation.

## Control Flow
For constant evaluation, zero, infinity, and NaN return unchanged; all other values are passed to `scalbn_impl`. Runtime calls use `std::scalbln`.

## Dependencies
Includes `scalbn.hpp`, `abs`, `isinf`, and `isnan`. It uses `<cfloat>` for `FLT_RADIX` indirectly through the implementation.

## Integration Points
This header is the long-exponent counterpart to `scalbn.hpp` and is used by ccmath adjacent-value calculations in `next.hpp`.

## Risks
The constexpr implementation loops once per exponent step, so very large positive or negative exponents can be expensive during constant evaluation. Overflow and underflow behavior follows repeated arithmetic, not necessarily platform exception behavior.

## Test/Build Signals
Builds only with ccmath. Test powers across positive and negative exponents, zero, infinities, NaNs, integral input promotion, and large exponent behavior.
