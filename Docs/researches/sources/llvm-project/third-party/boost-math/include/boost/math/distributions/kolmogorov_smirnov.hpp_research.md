# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/kolmogorov_smirnov.hpp

## Purpose

This header implements Boost.Math's first-order asymptotic Kolmogorov-Smirnov distribution. The distribution is parameterized by the number of observations `n` and models the limiting behavior of the one-sample Kolmogorov-Smirnov statistic, exposing CDF, PDF, quantiles, support, mode, and moments.

## Important APIs/Data Structures

- `template <class RealType = double, class Policy = policies::policy<> > class kolmogorov_smirnov_distribution` stores `n_obs_`.
- `number_of_observations()` returns the distribution parameter.
- `detail::kolmogorov_smirnov_quantile_guess()` supplies Newton-Raphson starting points.
- `detail::kolmogorov_smirnov_pdf_small_x()` and `detail::kolmogorov_smirnov_pdf_large_x()` implement separate convergent series for the PDF depending on `2 * x * x * n` relative to pi.
- Quantile functors return `(cdf - p, pdf)` or `(complemented cdf - p, -pdf)` for root finding.
- `detail::kolmogorov_smirnov_negative_pdf_functor` supports mode search by minimizing the negative PDF at `n == 1`.

## Control Flow

Construction stores `n` and validates it with `detail::check_df()`. `range` and `support` return `[0, max_value]`, reflecting the asymptotic approximation rather than the exact finite-sample `[0, 1]` support.

`pdf` checks that `x` is not NaN, validates `n`, rejects negative or non-finite `x`, and then chooses the small- or large-`x` derivative series. `cdf` validates similarly, returns zero when `x * x * n == 0`, and evaluates `jacobi_theta4tau(0, 2 * x * x * n / pi)`. Complemented `cdf` returns one at zero and uses `-jacobi_theta4m1tau()` for the large-argument branch to improve upper-tail accuracy.

Quantile functions validate probability and `n`, scale the heuristic starting point by `1 / sqrt(n)`, and solve with `tools::newton_raphson_iterate()` bounded between zero and one. The complemented quantile uses the complementary CDF functor and seeds with the guess for `1 - p`.

`mode` finds the minimizer of the negative `n == 1` PDF over `[0, 1]` using Brent minimization, then scales by `1 / sqrt(n)`. Mean, variance, skewness, kurtosis, and excess kurtosis use closed forms involving Boost constants, `ln_two`, and `zeta_three`.

## Dependencies

The header includes Boost distribution forwarding, complement support, common policy-aware validation, Jacobi theta special functions, tuple helpers, Newton-Raphson roots, and Brent minimization. It uses Boost constants extensively for pi-derived values, `ln_two`, and zeta values.

## Integration Points

The type participates in Boost.Math's distribution free-function API through ADL and the `kolmogorov_k` double alias. It integrates with `complement()` for upper-tail CDFs and quantiles, with `jacobi_theta` special functions for distribution evaluation, and with Boost root/minimization tools for quantiles and mode.

## Risks

- The implementation is explicitly asymptotic and first order; exact finite-sample behavior and Pelz-Good higher-order corrections are not implemented.
- Quantile root finding is bounded to `[0, 1]` even though the asymptotic range permits values above one, so extreme probabilities or small `n` may stress convergence or correctness.
- PDF series termination is based on zero deltas or relative delta ratios; unusual precision types or policy epsilon settings can change convergence behavior.
- Domain diagnostics say `x` must be `> 0`, but the implementation treats `x == 0` as a special valid CDF/complement value while `pdf(0)` falls into the small-`x` branch and returns zero.
- The distribution parameter is named as a number of observations but validated with `check_df()` and stored as `RealType`; non-integer positive values are therefore accepted.

## Test/Build Signals

Tests should instantiate the header with standard floating types, exercise both PDF branches around `2 * x * x * n == pi`, validate CDF/complement agreement, verify quantile-CDF round trips in central and tail regions, and check mode scaling with `1 / sqrt(n)`. Edge tests should include `x == 0`, negative and infinite `x`, invalid `n`, non-integer positive `n`, small `n`, large `n`, and restrictive root-iteration policies.
