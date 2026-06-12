# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/relative_difference.hpp

## Purpose
`relative_difference.hpp` provides helpers for comparing two numeric values by relative error and by units of machine epsilon. It is primarily a testing and diagnostics utility for floating-point numerical routines.

## Important APIs/Data Structures
- `boost::math::relative_difference(a, b)` returns the maximum of `abs((a-b)/a)` and `abs((a-b)/b)` after promotion.
- `boost::math::epsilon_difference(a, b)` divides the relative difference by the promoted type's epsilon and saturates at max value.
- Both APIs use `boost::math::tools::promote_args<T, U>::type` as the computation/result type.

## Control Flow
The function promotes both inputs, determines min/max representable values, screens NaNs as infinite difference, and treats infinities specially. Opposite nonzero signs return max difference. The remaining values are converted to magnitudes; zeros and denorm-like values are clamped to the minimum value before computing the symmetric relative difference.

## Dependencies
The header uses Boost.Math `fpclassify.hpp`, `tools/promotion.hpp`, and `tools/precision.hpp`. It uses standard math names through `BOOST_MATH_STD_USING`. A Mac OS X specialization for `double,double` handles platforms where `long double` has a range no wider than `double`.

## Integration Points
This header is consumed by Boost.Math tests and any callers that need policy-free numerical comparison helpers. It integrates with Boost.Math type promotion and precision utilities but does not use policy error handling.

## Risks
The comparison intentionally treats different signs as maximum difference, except when either side is zero. That is correct for many error metrics but can surprise callers comparing signed tiny values. Platform-specific long-double handling and `BOOST_MATH_NO_LONG_DOUBLE_MATH_FUNCTIONS` affect min/max clamping. NaN and infinity behavior is deliberately coarse.

## Test/Build Signals
Tests should cover equal finite values, opposite signs, zero versus denormal-scale values, NaN, same-signed infinities, mixed finite/infinite comparisons, and epsilon scaling. Platform builds with disabled long-double math and Apple long-double layouts are important compatibility signals.
