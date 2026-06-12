# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/gamma.hpp

## Purpose

This header implements Boost.Math's gamma distribution. It represents a positive shape and positive scale distribution and provides density, log density, CDF, quantile, complemented operations, moments, mode, and entropy.

## Important APIs/Data Structures

- `gamma_distribution<RealType, Policy>` stores `m_shape` and `m_scale`.
- Accessors are `shape()` and `scale()`.
- There is intentionally no `gamma` typedef because it would clash with the gamma special function name.
- `detail::check_gamma_shape`, `check_gamma_x`, and `check_gamma` validate distribution parameters and random-variable arguments.
- Public functions include `range`, `support`, `pdf`, `logpdf`, `cdf`, `quantile`, complemented `cdf` and `quantile`, `mean`, `variance`, `mode`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction stores the shape and scale, then validates both through `detail::check_gamma`. Distribution functions validate parameters and either `x` or probability input before computing.

`pdf` returns zero at `x == 0`; otherwise it delegates to `gamma_p_derivative(shape, x / scale) / scale`. `logpdf` computes the closed form `-k * log(theta) + (k - 1) * log(x) - lgamma(k) - x / theta`, returning quiet NaN for `x == 0`. `cdf` calls `gamma_p(shape, x / scale)`, while complemented `cdf` calls `gamma_q`. Quantiles call `gamma_p_inv` or `gamma_q_inv` and multiply by scale; upper endpoint cases raise overflow where appropriate.

Moment functions use direct formulas: mean `shape * scale`, variance `shape * scale^2`, mode `(shape - 1) * scale` when shape is at least one, skewness `2 / sqrt(shape)`, excess kurtosis `6 / shape`, kurtosis plus three, and entropy via `lgamma` and `digamma`.

## Dependencies

The header depends on Boost.Math config, tuple/numeric-limits helpers, `fwd.hpp`, gamma and digamma special functions, common distribution error handling, and complement support. It includes `derived_accessors.hpp` at the end for generic accessors.

## Integration Points

The implementation is a thin distribution wrapper over Boost.Math's incomplete gamma special functions. It participates in the standard distribution free-function API and complement framework. Other generic utilities can use its `value_type`, `policy_type`, `shape`, `scale`, and quantile/CDF support.

## Risks

The `x == 0` behavior differs between `pdf` and `logpdf`, and mathematically depends on shape, so callers should verify this matches expected Boost compatibility behavior. Endpoint probabilities can raise overflow. Entropy does not explicitly re-run parameter validation, relying on valid construction or caller discipline. Accuracy is delegated to the special-function implementations, especially for extreme shape, scale, and tail probabilities.

## Test/Build Signals

Tests should compile the template for multiple real types and verify parameter validation, special `x == 0` behavior, CDF/quantile round trips, complemented tails, moment formulas, and mode failure when shape is below one. No build or test command was run for this report.
