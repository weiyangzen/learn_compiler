# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/logaddexp.hpp

## Purpose

This header defines `boost::math::logaddexp`, a stable log-domain helper for computing `log(exp(x1) + exp(x2))` without directly forming potentially overflowing exponentials.

## Important APIs/Data Structures

- `template <typename Real> Real logaddexp(Real x1, Real x2) noexcept` is the only public API in this file.
- There are no custom data structures; the implementation uses local `Real` temporaries and standard math functions.

## Control Flow

The function first checks non-finite inputs with `boost::math::isfinite`. If `x1` is non-finite it returns `x1`; otherwise if `x2` is non-finite it returns `x2`. For finite values it computes `temp = x1 - x2`. If `temp > 0`, it returns `x1 + log1p(exp(-temp))`; otherwise it returns `x2 + log1p(exp(temp))`. This chooses the larger input as the base term and exponentiates only a non-positive difference.

## Dependencies

The header includes `<cmath>`, `<limits>`, `boost/math/special_functions/fpclassify.hpp`, and `boost/math/constants/constants.hpp`. The implementation directly uses `std::log1p`, `std::exp`, `std::abs` via local using declarations, though `abs` and constants are not materially used in the current body.

## Integration Points

`logsumexp.hpp` includes this header and uses `logaddexp` for the two-argument variadic case. It can also be used independently by consumers that need stable pairwise log-domain addition.

## Risks

The non-finite handling is simple and order-dependent: if both inputs are non-finite, `x1` wins. This may not model every NaN/infinity policy a caller expects, and the function is `noexcept`, so it does not use Boost.Math policy error handling. It uses `std::log1p` rather than Boost's policy-aware `boost::math::log1p`, which means behavior depends on standard library support for the `Real` type.

## Test/Build Signals

Tests should compare against direct high-precision calculations for ordinary values, widely separated magnitudes, equal values, infinities, and NaNs. Build checks should include simple inclusion with `logsumexp.hpp` and direct use with `float`, `double`, and `long double`.
