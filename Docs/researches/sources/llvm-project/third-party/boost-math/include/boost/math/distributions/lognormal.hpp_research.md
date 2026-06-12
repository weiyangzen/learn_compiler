# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/lognormal.hpp

## Purpose

This header implements Boost.Math's lognormal distribution template. It provides density, CDF, quantile, complement overloads, and summary statistics for a random variable whose logarithm follows a normal distribution with the configured location and scale.

## Important APIs and Data Structures

- `detail::check_lognormal_x()` validates that a variate is finite and nonnegative, raising a policy-controlled domain error otherwise.
- `lognormal_distribution<RealType, Policy>` stores `m_location` and `m_scale`, exposes `location()` and `scale()`, and defines `value_type` and `policy_type`.
- `lognormal` is a `lognormal_distribution<double>` alias.
- Deduction guides promote constructor arguments through `boost::math::tools::promote_args`.
- Distribution functions include `range`, `support`, `pdf`, `cdf`, `quantile`, complement overloads for `cdf` and `quantile`, and statistics functions.
- Statistics APIs include `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

The constructor initializes the location and scale, then validates both with common Boost.Math error handlers. Public free functions usually validate scale, location, and the variate or probability before computing results.

`range()` and `support()` return `[0, max_value<RealType>()]`. `pdf()` rejects invalid inputs, returns zero at `x == 0`, then evaluates the lognormal density with `log(x)`, the squared standardized exponent, and normalization by `sigma * sqrt(2*pi) * x`.

`cdf()` returns zero at `x == 0`, constructs `normal_distribution<RealType, Policy>(location, scale)`, and returns `cdf(norm, log(x))`. `quantile()` validates probability, returns zero at `p == 0`, raises overflow at `p == 1`, and returns `exp(quantile(norm, p))`.

Complemented CDF returns one at `x == 0`, otherwise delegates to `cdf(complement(norm, log(x)))`. Complemented quantile returns zero at upper-tail probability one, raises overflow at upper-tail probability zero, and returns `exp(quantile(complement(norm, c.param)))`.

The summary functions use closed-form formulas: mean is `exp(mu + sigma^2 / 2)`, variance uses `expm1(sigma^2)` for precision, mode is `exp(mu - sigma^2)`, median is `exp(mu)`, skewness and kurtosis use exponential formulas in `sigma^2`, and entropy is `mu + log(2*pi*e*sigma^2)/2`.

## Dependencies

The header depends on Boost.Math configuration, tuple and promotion utilities, distribution forward declarations, `normal_distribution`, `expm1`, common error handling, policy error handling, and constants. It includes `detail/derived_accessors.hpp` after distribution accessor definitions.

Its most important computational dependency is `boost/math/distributions/normal.hpp`, used to implement CDF and quantile behavior through normal distribution transformations. It also relies on `boost::math::expm1` for numerically stable variance and skewness/kurtosis formulas.

## Integration Points

This distribution follows the Boost.Math free-function distribution API. Generic calls to `pdf`, `cdf`, `quantile`, `mean`, and related functions resolve through overloads in this header. Complement support is provided for upper-tail CDF and quantile calls through `complemented2_type<lognormal_distribution<RealType, Policy>, RealType>`.

Policy integration flows into validation, normal distribution delegation, `expm1`, and overflow handling. Derived accessors are integrated by including the common derived-accessors header at the end of the file after the primary functions have been declared.

## Risks

`detail::check_lognormal_x()` rejects non-finite `x`, so positive infinity is treated as a domain error rather than a CDF limit of one or PDF limit of zero. This may be consistent with local Boost.Math conventions for lognormal variates, but it is a behavior tests should pin down.

The `median()` function returns `exp(mu)` without explicitly validating scale or location, unlike most other statistics. If callers expect uniform policy validation for invalid distribution parameters, this function is an exception to that pattern.

Quantile and moment formulas can overflow for large `mu`, large `sigma`, or extreme probabilities after normal quantile delegation. Endpoint behavior is policy-controlled and should not be assumed to be plain infinity or exception-free.

## Test and Build Signals

Tests should cover invalid negative and infinite variates, exact `x == 0`, ordinary positive variates, probability endpoints, complement identities, and agreement between `cdf(lognormal(mu, sigma), x)` and `cdf(normal(mu, sigma), log(x))`. Quantile tests should verify `quantile(dist, p)` equals `exp(quantile(normal(mu, sigma), p))` away from endpoints.

Moment tests should cover known closed-form values and precision-sensitive cases for small `sigma`, especially variance using `expm1`. Build signals include successful inclusion with normal distribution support, policy customization, `complement()` overload resolution, and instantiation across supported real types.
