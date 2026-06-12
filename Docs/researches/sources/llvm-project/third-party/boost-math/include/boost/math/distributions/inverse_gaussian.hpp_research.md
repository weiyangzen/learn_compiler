# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/inverse_gaussian.hpp

## Purpose

This header implements Boost.Math's inverse Gaussian distribution, also known as the Wald distribution. It provides density, log-density, CDF, complement, numerically iterated quantiles, support/range, and summary statistics for a positive continuous distribution parameterized by mean/location and scale.

## Important APIs/Data Structures

- `template <class RealType = double, class Policy = policies::policy<> > class inverse_gaussian_distribution` stores `m_mean` and `m_scale`.
- Accessors include `mean()`, `location()`, `scale()`, and `shape()` where shape is `scale / mean`.
- Free functions define `range`, `support`, `pdf`, `logpdf`, `cdf`, complemented `cdf`, `quantile`, complemented `quantile`, `mean`, `scale`, `shape`, `standard_deviation`, `mode`, `skewness`, `kurtosis`, and `kurtosis_excess`.
- `inverse_gaussian_quantile_functor` and `inverse_gaussian_quantile_complement_functor` provide function/derivative pairs for Newton-Raphson root finding.
- `detail::guess_ig()` computes an initial quantile guess using a lognormal-style approximation for large shape and a gamma approximation for smaller shape.

## Control Flow

The constructor validates scale, location, and positive mean through common error-handling helpers. `range` and `support` return `[0, max_value]`.

`pdf` validates parameters and positive `x`, returns zero at `x == 0`, then evaluates the closed-form inverse Gaussian density. `logpdf` performs the same validation and uses the logarithmic density formula, returning quiet NaN at `x == 0`.

`cdf` validates input, returns zero at `x == 0`, then evaluates the standard normal CDF formula with two normal terms and an exponential factor. Complemented `cdf` uses normal complement calls and a rearranged expression intended to reduce cancellation in the upper tail.

`quantile` has no closed form. It validates parameters and probability, handles `p == 0` as zero and `p == 1` as overflow, generates a starting guess with `detail::guess_ig()`, and calls `tools::newton_raphson_iterate()` using `cdf - p` and `pdf` as the derivative. Complemented quantile uses a similar flow with the complementary CDF and `-pdf` derivative.

## Dependencies

The header depends on Boost.Math configuration, integer and tuple helpers, `erf`/normal distribution support, gamma distribution support for quantile guesses, complement wrappers, common error handling, root-finding tools, and policy/error handling facilities.

## Integration Points

It follows the Boost.Math distribution API and supports both direct and complemented probability flows. The `location()` and `scale()` accessors are explicitly provided for generic `find_location` and `find_scale` style code. The final `derived_accessors.hpp` include makes generic derived accessors available after distribution-specific functions have been declared.

## Risks

- The CDF formulas include `exp(2 * scale / mean)`, which can overflow for large scale-to-mean ratios; comments note numerical problems for large scale or small `x`.
- Quantile quality depends on heuristic initial guesses and Newton-Raphson convergence. Failure is reported through `raise_evaluation_error` when the iteration limit is exhausted.
- Complemented quantile uses `detail::guess_ig(q, mean, scale)` directly for the upper-tail probability rather than the lower-tail probability, so tail behavior deserves dedicated tests.
- `kurtosis()` returns `15 * mean / scale - 3`, while `kurtosis_excess()` returns `15 * mean / scale`; the naming relationship is opposite of the common convention where kurtosis equals excess plus three.
- `logpdf(x == 0)` returns NaN, while `pdf(x == 0)` and `cdf(x == 0)` return zero.

## Test/Build Signals

Build coverage should instantiate the distribution with default and promoted constructor arguments and include root-finding paths. Tests should cover parameter validation, `x == 0`, small and large `scale / mean`, CDF/complement consistency, quantile round trips across central and tail probabilities, iteration-limit behavior under restrictive policies, and statistic formulas including the kurtosis naming relationship.
