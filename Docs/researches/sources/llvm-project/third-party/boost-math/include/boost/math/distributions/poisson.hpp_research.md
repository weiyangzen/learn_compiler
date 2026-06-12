# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/poisson.hpp

## Purpose

This header implements Boost.Math's Poisson distribution, modeling counts over a fixed interval with mean rate lambda. It provides the distribution class, mass/log-mass functions, CDF/complement, quantile inversion, moments, and policy-aware validation. Like related discrete distributions in Boost.Math, it accepts real-valued `k` because incomplete gamma functions provide the implementation.

## Important APIs/Data Structures

- `boost::math::poisson_distribution<RealType, Policy>` stores mean `m_l` and exposes `mean()`.
- `boost::math::poisson` aliases the double specialization.
- `poisson_detail` contains `check_mean`, `check_mean_NZ`, `check_dist`, `check_k`, `check_dist_and_k`, `check_prob`, and `check_dist_and_prob`.
- Free functions implement `range`, `support`, `mean`, `mode`, `variance`, `skewness`, `kurtosis_excess`, `kurtosis`, `pdf`, `logpdf`, `cdf`, complemented `cdf`, `quantile`, and complemented `quantile`.

## Control Flow

Construction requires a finite positive mean through `check_dist`, even though one detail helper can validate non-negative means for contexts that need it. `pdf` validates mean and count, handles `mean == 0` and `k == 0` specially, and otherwise returns `gamma_p_derivative(k + 1, mean)`. `logpdf` uses the stable `-lgamma(k + 1) + k * log(mean) - mean` expression for positive `k` and mean, falling back to `log(pdf(...))` otherwise.

The lower-tail CDF maps to `gamma_q(k + 1, mean)`, while the complemented CDF maps to `gamma_p(k + 1, mean)` and uses `-expm1(-mean)` for `k == 0`. Quantile and complemented quantile validate probabilities, handle endpoints, compute an initial guess from either the mean or `inverse_poisson_cornish_fisher`, choose a multiplicative search factor based on the mean and guess, and delegate to `detail::inverse_discrete_quantile`.

## Dependencies

The header depends on Boost.Math config, tuple and integer helpers, numeric limits, distribution forward declarations, gamma special functions, truncation, complements, common error handling, `fpclassify`, factorial support, root tools, and `detail/inv_discrete_quantile.hpp`. It includes `detail/derived_accessors.hpp` at the end.

## Integration Points

The implementation follows Boost.Math's distribution free-function API and complement protocol. Quantile behavior integrates with the policy `discrete_quantile_type`, so users can control rounding behavior for discrete inverse probabilities. Incomplete gamma functions are the primary numerical backend, tying Poisson accuracy to shared special-function implementations.

## Risks

The header documents mathematical discreteness but accepts non-integral counts; callers must round externally for strict count semantics. The treatment of mean zero is split across helpers and special cases, so edits can accidentally make construction and function-level behavior inconsistent. Quantile endpoints report overflow at probability one or complement zero. Tail quantile accuracy depends on Cornish-Fisher guesses and inverse discrete quantile convergence.

## Test/Build Signals

Tests should include small and large means, `k == 0`, non-integral `k`, CDF/complement agreement, `pdf` versus `logpdf`, quantile endpoints, discrete quantile policies, and invalid mean/count/probability handling. Build signals come from template instantiation of all public free functions and derived accessors.
