# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/inverse_gamma.hpp

## Purpose

This header implements Boost.Math's inverse gamma distribution, a positive continuous distribution for the reciprocal of a gamma-distributed variable. It supplies the Boost distribution API for density, log-density, CDF, complement, quantiles, support, and common statistics.

## Important APIs/Data Structures

- `detail::check_inverse_gamma_shape()` accepts finite shape values `>= 0`, allowing shape zero as a special case.
- `detail::check_inverse_gamma_x()` validates finite random variates `>= 0`.
- `detail::check_inverse_gamma()` combines scale and shape validation.
- `template <class RealType = double, class Policy = policies::policy<> > class inverse_gamma_distribution` stores `m_shape` and `m_scale`.
- Accessors `shape()` and `scale()` expose the two parameters.
- Free functions implement `range`, `support`, `pdf`, `logpdf`, `cdf`, complemented `cdf`, `quantile`, complemented `quantile`, `mean`, `variance`, `mode`, `skewness`, `kurtosis_excess`, and `kurtosis`.
- `using inverse_gamma = inverse_gamma_distribution<double>` supplies the double-precision alias.

## Control Flow

The constructor initializes shape and scale, then validates them with `detail::check_inverse_gamma()`. `range` and `support` both advertise `[0, max_value]`.

`pdf` first validates parameters, returns zero at `x == 0`, validates `x`, then transforms through the gamma derivative: it computes `scale / x`, feeds that into `gamma_p_derivative(shape, ...)`, multiplies by `scale`, and divides by `x * x` for the reciprocal transform. `logpdf` follows the direct logarithmic formula `shape * log(scale) + (-shape - 1) * log(x) - lgamma(shape) - scale / x`, with special handling for `x == 0` and `x * x` overflow checks.

`cdf` returns `gamma_q(shape, scale / x)` for positive `x`; complemented `cdf` returns `gamma_p(shape, scale / x)`. Quantile functions invert those gamma tails using `gamma_q_inv()` for lower-tail quantiles and `gamma_p_inv()` for complemented quantiles, then compute `scale / inverse`, with explicit overflow checks when the reciprocal would exceed the representable range.

Statistic functions use closed forms and validate shape thresholds: mean requires `shape > 1`, variance `shape > 2`, skewness `shape > 3`, and kurtosis `shape > 4`.

## Dependencies

The header depends on Boost.Math config, tuple and numeric-limit helpers, distribution forward declarations, gamma special functions, common error handling, and complement support. It uses policy-aware functions such as `check_scale`, `check_probability`, `raise_domain_error`, and `raise_overflow_error`.

## Integration Points

The file fits into the standard Boost distribution mechanism through free functions found by ADL, the `inverse_gamma` alias, C++ deduction guides, complement dispatch via `complemented2_type`, and the final `detail/derived_accessors.hpp` include. It is also a conceptual and numerical dependency point for the inverse chi-squared distribution, which mirrors its gamma-tail formulas.

## Risks

- Shape zero is accepted by parameter validation, but several formulas call gamma functions or `lgamma(shape)` where shape zero can be singular; callers must rely on policy behavior and test coverage for this edge.
- In `pdf`, there is an inner `if(x < 0)` after `check_inverse_gamma_x()` has rejected negative `x`, so the guarded overflow branch is effectively unreachable for normal policy behavior.
- `logpdf` returns quiet NaN at `x == 0`, while `pdf` returns zero and `cdf` returns zero; this difference is mathematically plausible but should be documented by tests.
- Quantile endpoints are sensitive: `p == 1` for lower-tail quantile and `q == 0` for complemented quantile raise overflow.

## Test/Build Signals

Header-only instantiation should cover construction, deduction guides, `pdf`/`logpdf`/`cdf` consistency, complement consistency, and quantile-CDF round trips. Edge tests should include `x == 0`, negative and infinite variates, shape thresholds 0, 1, 2, 3, and 4, very large `x`, tiny `scale / x`, and endpoint probabilities under multiple Boost policy configurations.
