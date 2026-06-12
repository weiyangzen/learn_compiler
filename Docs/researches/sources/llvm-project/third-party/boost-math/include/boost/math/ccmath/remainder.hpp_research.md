# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/remainder.hpp

## Purpose
Implements constexpr-compatible `remainder` following the `std::remainder` style operation `x - n*y`, where `n` is the nearest integer to `x/y`.

## Important APIs/Data Structures
Public APIs are `remainder(Real, Real)`, the mixed-type promoted overload, `remainderf`, and `remainderl`. Internal `detail::remainder_impl` computes `modf(x / y, &n)` and adjusts `n` when the fractional part is above `0.5` or below `-0.5`.

## Control Flow
The constexpr branch checks invalid inputs: infinite numerator with non-NaN denominator, zero denominator with non-NaN numerator, and NaNs. It returns quiet NaN or propagates NaNs accordingly, otherwise calls `remainder_impl`. Runtime calls dispatch to `std::remainder`.

## Dependencies
Uses ccmath `abs`, `isinf`, `isnan`, `isfinite`, and `modf`, plus `boost::math::tools::promote_args_t` for mixed arguments.

## Integration Points
Provides the ccmath layer's modulo-like primitive for code needing compile-time floating arithmetic. The mixed overload aligns with Boost.Math promotion conventions.

## Risks
Tie-to-even behavior is not explicit in `remainder_impl`; it adjusts only when the fractional part is strictly beyond half. Tests must confirm whether half cases match the intended standard semantics. Division overflow/underflow can also affect extreme inputs.

## Test/Build Signals
Builds only when ccmath is available. Key tests include zero divisors, infinite numerators, NaN propagation, mixed integer/floating arguments, signs of results, and exact half-quotient cases.
