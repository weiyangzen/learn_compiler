# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/saspoint5.hpp

## Purpose

This header implements Boost.Math's SaS point5 distribution, a symmetric stable distribution with stability parameter 0.5. It provides a templated `saspoint5_distribution<RealType, Policy>` with location and scale parameters, plus standard distribution operations such as `pdf`, `cdf`, `quantile`, complement overloads, range/support, median, mode, and entropy. The implementation is header-only and optimized around fixed rational approximations for 53-bit and 113-bit precision floating-point types.

## Important APIs and Data Structures

- `saspoint5_distribution<RealType, Policy>` stores `mu` as the location parameter and `c` as the scale parameter.
- `saspoint5` is the `double` convenience typedef.
- Public accessors are `location()` and `scale()`.
- Distribution APIs include `pdf`, `cdf`, `quantile`, complemented `cdf`/`quantile`, `range`, `support`, `mode`, `median`, and `entropy`.
- Undefined moment APIs `mean`, `variance`, `skewness`, `kurtosis`, and `kurtosis_excess` intentionally trigger `Policy::assert_undefined_type` static assertions and raise domain errors.
- The `detail` namespace contains precision-dispatched helpers for `pdf`, `cdf`, `quantile`, and entropy. These helpers use `boost::math::integral_constant<int, 53>` and `integral_constant<int, 113>` tags chosen from `policies::precision`.

## Control Flow

Construction stores the parameters and validates location and scale through common Boost.Math error handling helpers. The public `pdf`, `cdf`, `quantile`, and entropy functions are thin wrappers over `detail::saspoint5_*_imp` helpers.

For `pdf`, the implementation validates location, scale, and `x`, promotes the type to determine precision, normalizes `x` to `(x - location) / scale`, and calls a precision-specific approximation. The base PDF approximation is symmetric: it evaluates only the positive side by taking `abs(x)` and then divides by scale after location/scale normalization.

For `cdf`, the implementation validates inputs, selects the 53-bit or 113-bit approximation, normalizes by location and scale, then uses distribution symmetry to handle positive and negative `x` and complement mode. Positive-side CDF approximations are stored as rational approximations over many intervals.

For `quantile`, the implementation validates location, scale, and probability, dispatches by precision, and maps lower-tail versus upper-tail and complement cases using symmetry. The final result is `location + scale * standardized_quantile`.

For entropy, the implementation returns a precomputed standardized entropy constant for the active precision and adds `log(scale)`.

## Dependencies

The file depends on Boost.Math configuration, numeric limits, constants, big constants, complement wrappers, common distribution error handling, rational polynomial evaluation, promotion utilities, type traits, and policies. It conditionally includes distribution forward declarations and `<cmath>` outside NVRTC builds. Numerical work depends heavily on `tools::evaluate_polynomial`, `BOOST_MATH_BIG_CONSTANT`, `policies::precision`, `policies::raise_domain_error`, and `numeric_limits`.

## Integration Points

The class follows the Boost.Math distribution customization pattern: free functions in `boost::math` operate on the distribution type, complement support uses `complemented2_type`, and the distribution exposes `value_type` and `policy_type`. The public APIs are intended to be found through Boost.Math's generic distribution interface. The file includes `derived_accessors.hpp` directly near the top rather than using the end-of-file include pattern seen in several older distribution headers.

## Risks

The implementation only supports known precision types up to 113 mantissa bits; unsupported types fail at compile time through a `static_assert`. Most numerical behavior depends on large coefficient tables, so any accidental coefficient edit or interval-boundary change can cause subtle accuracy regressions. Undefined moment functions deliberately fail under policies that assert undefined behavior, which can surprise generic code that assumes every distribution supports finite moments. Input validation rejects invalid location, scale, probability, and `x` through policy-controlled error handling, so behavior varies with policy configuration.

## Test/Build Signals

Useful build signals are successful template instantiation for `float`, `double`, and 113-bit-capable real types, plus compile-time rejection for wider unsupported precision. Runtime tests should cover symmetry of `pdf`, lower/upper tail `cdf`, complemented `cdf`, direct and complemented `quantile`, location/scale transformations, entropy's `log(scale)` adjustment, and the undefined moment APIs under the repository's selected Boost.Math policy settings. Boundary tests around the approximation intervals are important because the core implementation is piecewise rational.
