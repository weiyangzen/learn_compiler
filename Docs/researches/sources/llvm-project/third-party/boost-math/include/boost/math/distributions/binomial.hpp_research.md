# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/binomial.hpp

## Purpose
This header implements the binomial distribution for the number of successes in `n` Bernoulli trials. It provides PMF, CDF, complemented CDF, quantile, statistics, and confidence-bound helpers for the success fraction and trial count.

## Important APIs/Data Structures
- `binomial_distribution<RealType, Policy>` stores `m_n` and `m_p`.
- `binomial` is a default `binomial_distribution<>` typedef.
- `binomial_detail` validates trial count, success fraction, successes, and probabilities.
- `inverse_binomial_cornish_fisher` creates quantile guesses.
- Static helpers include `find_lower_bound_on_p`, `find_upper_bound_on_p`, `find_minimum_number_of_trials`, and `find_maximum_number_of_trials`.

## Control Flow
Construction validates `n >= 0` and `0 <= p <= 1`. `pdf` handles degenerate `p` and `n` cases, then computes the mass via `ibeta_derivative(k + 1, n - k + 1, p) / (n + 1)`. `cdf` uses `ibetac(k + 1, n - k, p)`, while the complement uses `ibeta`. Quantile validation feeds a Cornish-Fisher starting guess into `detail::inverse_discrete_quantile` with policy-selected rounding.

## Dependencies
The file depends on Boost special beta functions, complement wrappers, common error handling, `detail/inv_discrete_quantile.hpp`, floating-point classification, root tools, and standard `<utility>`.

## Integration Points
It is a discrete distribution front end integrated with Boost policy rounding through `Policy::discrete_quantile_type`. It uses incomplete beta functions shared with beta distribution support and includes `detail/derived_accessors.hpp` last.

## Risks
The code accepts `RealType` trial and success counts even though the mathematical model is discrete; callers must enforce integral values if needed. The static confidence helpers use chained validation with `&&` patterns that should be reviewed carefully when changing error handling. Quantile behavior depends strongly on policy rounding and support bounds.

## Test/Build Signals
Tests should cover degenerate `p = 0` and `p = 1`, `n = 0`, PMF/CDF agreement with known values, complement consistency, all discrete quantile policies, confidence interval helpers, and large-`n` quantile convergence.
