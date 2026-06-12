# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_i1.hpp

## Purpose
This header implements the internal Boost.Math kernel for the modified Bessel function of the first kind, order one, `I_1(x)`. Like `bessel_i0.hpp`, it is a precision-specialized approximation table and dispatch layer intended for use below the public special-function API.

## Important APIs/Data Structures
The user of this detail header calls `boost::math::detail::bessel_i1(const T& x)`. It forwards to `bessel_i1_imp` overloads specialized on integral precision tags `24`, `53`, `64`, `113`, or `0`. Coefficients are held in static arrays, evaluated with `tools::evaluate_polynomial`, and extended-precision constants use `BOOST_MATH_BIG_CONSTANT`.

## Control Flow
The small-argument path uses the odd-function structure of `I_1`, forming `a = x*x/4`, evaluating a small polynomial, then returning `x * Q(a) / 2`. Larger arguments use asymptotic forms proportional to `exp(x) / sqrt(x)` times a polynomial in `1/x`. For some precision families the interval is split at additional boundaries such as `20`, `100`, or `500`; the largest-range path splits exponentiation into two `exp(x/2)` factors to reduce premature overflow.

## Dependencies
The header includes Boost configuration, polynomial/rational tools, big constants, assertions, type traits, numeric limits, and precision helpers. It relies on ADL-enabled standard functions via `BOOST_MATH_STD_USING`.

## Integration Points
This is the order-one fast path for modified Bessel `I` calculations and recurrence seed logic in higher-level Boost.Math functions. It pairs structurally with `bessel_i0.hpp` and feeds integer-order or fractional-order logic when the order reduces to one.

## Risks
The implementation assumes callers have handled domain and sign policy decisions. Since `I_1` is odd mathematically but this detail routine is generally fed positive magnitudes by callers, sign handling must remain coordinated with wrappers. Accuracy is sensitive to coefficient tables and interval split points.

## Test/Build Signals
Useful tests cover `x == 0`, small `x`, interval boundaries around `7.75`, medium-range transitions, and near-overflow values. Build coverage should include native float/double, extended precision, and `BOOST_MATH_USE_FLOAT128` builds to exercise the precision-tag dispatch.
