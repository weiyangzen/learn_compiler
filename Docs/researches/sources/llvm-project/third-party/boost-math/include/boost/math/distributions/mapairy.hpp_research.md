# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/mapairy.hpp

## Purpose

`mapairy.hpp` implements Boost.Math's Map-Airy probability distribution as a header-only, templated distribution. It provides the public `boost::math::mapairy_distribution<RealType, Policy>` type, the `mapairy_distribution<double>` alias `mapairy`, and Boost distribution free functions for density, cumulative probability, inverse cumulative probability, support/range, and selected statistics.

The implementation is approximation-driven. Nearly all numeric work is handled by internal `detail::mapairy_*_imp_prec` helpers containing piecewise rational approximations for 53-bit and 113-bit mantissa precision. The public distribution adds location/scale transformation around those standard-form approximations.

## Important APIs and Data Structures

- `mapairy_distribution<RealType, Policy>` stores two parameters: `mu` for location and `c` for scale. The constructor defaults to location `0` and scale `1`, and validates both through Boost.Math common error-handling helpers.
- `location()` and `scale()` expose the stored parameters.
- `pdf(dist, x)` delegates to `detail::mapairy_pdf_imp`, standardizes `x` as `(x - location) / scale`, evaluates the standard-form density, and divides by scale.
- `cdf(dist, x)` delegates to `detail::mapairy_cdf_imp` with `complement == false`.
- `cdf(complement(dist, x))` uses the same implementation with `complement == true` through `complemented2_type`.
- `quantile(dist, p)` and `quantile(complement(dist, p))` delegate to `detail::mapairy_quantile_imp`, then transform the standard quantile by `location + scale * q`.
- `range()` and `support()` both report the full real line, using infinities when available and `tools::max_value<RealType>()` otherwise.
- `mean()` returns the location parameter. `variance()` returns infinity. `mode()`, `median()`, and `entropy()` use fixed standard-form constants plus location/scale adjustment where appropriate.
- `skewness()`, `kurtosis()`, and `kurtosis_excess()` are intentionally undefined. They use `Policy::assert_undefined_type` and `policies::raise_domain_error` to reject those calls or return policy-controlled NaN behavior.

The core data structures are static coefficient arrays `P` and `Q` embedded in each approximation branch. The 113-bit versions use `BOOST_MATH_BIG_CONSTANT`; 53-bit versions use `static_cast<RealType>` literals.

## Control Flow

The public call path is shallow:

1. Constructing `mapairy_distribution` validates location and scale.
2. `pdf`, `cdf`, `quantile`, `mode`, `median`, and `entropy` each revalidate relevant parameters using Boost.Math detail checks.
3. Each implementation selects a precision tag from `policies::precision<result_type, Policy>`: 53 bits, 113 bits, or compile-time failure.
4. Standard-form helpers dispatch to positive-side or negative-side approximations, then apply location/scale transformations at the outer layer.

For the density:

- `mapairy_pdf_imp_prec` splits on the sign of standardized `x`.
- `mapairy_pdf_plus_imp_prec` uses piecewise rational intervals for `x >= 0`, with finite intervals up to `64` and an asymptotic branch based on `1 / sqrt(x * x * x)`.
- `mapairy_pdf_minus_imp_prec` handles `x < 0`, with separate branches around `[-1, 0)`, `[-2, -1)`, and farther negative intervals. Deep negative values multiply rational terms by `exp(2*x*x*x/27) * sqrt(-x)`, and eventually return zero beyond supported approximation cutoffs.

For the CDF:

- `mapairy_cdf_imp_prec` converts positive-side approximations into the lower or upper probability by subtracting from one where needed.
- Positive standardized `x` uses `mapairy_cdf_plus_imp_prec`; negative standardized `x` uses `mapairy_cdf_minus_imp_prec`.
- Tail code includes overflow-aware choices such as checking `isnormal(x_cube)` before deciding whether to use `1 / sqrt(x_cube)` or `1 / pow(sqrt(x), 3)`.

For quantiles:

- `mapairy_quantile_imp_prec` keeps the argument near the lower tail by flipping probabilities larger than `0.5`, and then chooses either lower-tail or upper-tail approximation depending on complement state.
- `mapairy_quantile_lower_imp_prec` covers negative/lower quantiles. It uses central probability intervals first, then increasingly small-probability branches based on `ilogb(p)`, `log2(ldexp(...))`, and eventually `-infinity`.
- `mapairy_quantile_upper_imp_prec` covers upper quantiles. Its extreme tail asymptote is proportional to `1 / cbrt(p * p * two_pi)`, with a fallback using separate `cbrt(p)` calls if `p * p` is subnormal.

## Dependencies

This header depends on Boost.Math infrastructure rather than project-local code:

- Configuration and portability: `boost/math/tools/config.hpp`, `BOOST_MATH_GPU_ENABLED`, `BOOST_MATH_STATIC`, MSVC warning pragmas, and optional NVRTC handling.
- Numeric traits/constants: `boost/math/tools/numeric_limits.hpp`, `boost/math/constants/constants.hpp`, `boost/math/tools/big_constant.hpp`.
- Polynomial and special-function support: `boost/math/tools/rational.hpp` for `tools::evaluate_polynomial`, `boost/math/special_functions/cbrt.hpp`, and standard math functions brought in with `BOOST_MATH_STD_USING`.
- Distribution framework: `boost/math/distributions/complement.hpp`, `detail/common_error_handling.hpp`, `detail/derived_accessors.hpp`, and `boost/math/distributions/fwd.hpp` outside NVRTC.
- Policy machinery: `boost/math/policies/policy.hpp`, `boost/math/policies/error_handling.hpp`, and `boost/math/tools/promotion.hpp`.
- Utility types: `boost/math/tools/tuple.hpp` for `boost::math::pair` and `boost::math::integral_constant`.

## Integration Points

`mapairy_distribution` follows the standard Boost.Math distribution pattern: users include the header, instantiate the distribution, and call free functions found by namespace lookup. Complement integration is provided through `cdf(complement(dist, x))` and `quantile(complement(dist, p))`, matching other Boost.Math distributions.

The file also integrates with Boost.Math policy behavior. Invalid location, scale, `x`, or probability inputs are routed through the selected `Policy`; undefined higher moments use the policy's undefined-assert path and domain-error handler. Precision support is integrated through policy-selected mantissa precision and rejects unsupported arbitrary precision at compile time.

The `BOOST_MATH_GPU_ENABLED` annotations indicate that the public and internal functions are intended to remain usable in Boost.Math GPU-enabled builds, subject to the included math operations and static data support.

## Risks

- The implementation is dense with hand-generated rational approximation coefficients. Small transcription, interval-boundary, or transformation errors would cause silent numeric regressions rather than obvious structural failures.
- Only known precision up to 113 mantissa bits is supported. Higher precision or unknown precision types hit a `static_assert`, so arbitrary multiprecision users cannot automatically use this distribution.
- Extreme tails rely on asymptotic formulas, `ilogb`, `ldexp`, `log2`, `exp`, `sqrt`, `pow`, and `cbrt`. Subnormal and overflow handling is explicit in some branches but remains a high-risk area for platform differences.
- Several negative-tail PDF/CDF branches return zero beyond cutoffs (`-32` for 53-bit and `-64` for some 113-bit paths). That is numerically pragmatic but can matter to callers expecting nonzero denormal tails.
- `variance()` returns infinity while skewness and kurtosis APIs are domain errors. Generic distribution consumers that assume all moments are finite or defined need to handle these cases.
- The public constructor validates parameters but does not store the validation result; correctness depends on `check_location` and `check_scale` enforcing policy side effects in the normal Boost.Math way.
- The CDF implementation uses subtraction from one for one side of the distribution. Complement overloads reduce cancellation risk for tail probabilities, but direct `cdf` in far tails can still be sensitive to rounding.

## Test and Build Signals

- This is a header-only Boost.Math distribution file under LLVM's vendored `third-party/boost-math` tree. Its build signal is template instantiation by downstream consumers rather than a standalone object target.
- The local research manifest lists this file as `group_006482`, confirming it is a single-file research item in subset B.
- A useful compile smoke test would include this header, instantiate `boost::math::mapairy_distribution<double>`, and exercise `pdf`, `cdf`, `quantile`, `cdf(complement(...))`, `mode`, `median`, and `entropy`.
- Numeric regression tests should compare 53-bit and 113-bit paths against reference values across interval boundaries: `x` near `0`, `1`, `2`, `4`, `8`, `16`, `32`, `64`, and negative boundaries `-1`, `-2`, `-4`, `-8`, `-16`, `-32`, `-64`.
- Policy tests should cover invalid scale, NaN/invalid `x`, invalid probabilities, unsupported precision types, and undefined moment calls for skewness/kurtosis.
- Tail tests are especially important for `quantile` at probabilities around powers of two, since branch selection uses `ilogb(p)` and scaled logarithms.
