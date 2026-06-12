# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/geometric.hpp

## Purpose

This header implements the Boost.Math geometric distribution for the number of failures before the first success. It stores a success probability and exposes probability mass, cumulative probabilities, quantiles, moments, and several parameter-estimation helpers.

## Important APIs/Data Structures

- `geometric_distribution<RealType, Policy>` stores `m_p`, the success fraction.
- `typedef geometric_distribution<double> geometric` is the double-precision alias.
- Accessors are `success_fraction()` and `successes()`, with `successes()` fixed at one.
- `geometric_detail` provides `check_success_fraction`, `check_dist`, `check_dist_and_k`, and `check_dist_and_prob`.
- Static helper functions estimate confidence bounds and trial counts: `find_lower_bound_on_p`, `find_upper_bound_on_p`, `find_minimum_number_of_trials`, and `find_maximum_number_of_trials`.
- Public functions include `range`, `support`, `mean`, `mode`, `variance`, `skewness`, `kurtosis`, `kurtosis_excess`, `pdf`, `cdf`, `logcdf`, complemented `cdf`/`logcdf`, and quantile overloads.

## Control Flow

Construction validates that the success fraction is finite and in `[0, 1]`. Density/CDF functions validate both distribution parameters and failure count `k`, requiring finite `k >= 0`.

The PMF returns `p` for `k == 0` and otherwise computes `p * pow(1 - p, k)`. The CDF uses `log1p(-p) * (k + 1)` and `expm1` to avoid precision loss in `1 - (1 - p)^(k+1)`. Complemented CDF returns `exp(log1p(-p) * (k + 1))`, and complemented log-CDF returns that exponent directly. Quantile functions handle endpoint probabilities explicitly, then use logarithmic inversion: lower-tail quantile uses `log1p(-x) / log1p(-p) - 1`; upper-tail quantile uses `log(x) / log1p(-p) - 1`.

The parameter-estimation helpers delegate to incomplete beta inverse functions, mirroring negative-binomial formulas with one success.

## Dependencies

Dependencies include Boost.Math config, tuple/numeric-limits tools, `fwd.hpp`, incomplete beta functions, complement support, common error handling, `fpclassify`, root tools, inverse discrete quantile detail, and `log1p`.

## Integration Points

The distribution conforms to Boost.Math's free-function distribution interface and uses complement wrappers for upper-tail calculations. It shares formulas and conceptual structure with the negative-binomial distribution with `successes == 1`. The final `derived_accessors.hpp` inclusion supplies derived operations such as standard deviation, hazard, and cumulative hazard.

## Risks

Although `p == 0` and `p == 1` pass validation, formulas for mean, variance, skewness, kurtosis, and logarithmic inversions can divide by zero or encounter logarithm singularities. Quantile functions return real-valued failure counts rather than rounding through an inverse discrete quantile policy in this header body, so callers must understand Boost.Math's discrete quantile policy interactions. Some validation compound conditions in static helper functions appear to use `&&` where independent checks might be expected, so invalid combinations need tests. The PMF uses `1 - p` directly and may lose precision for very small `p`.

## Test/Build Signals

Tests should cover `p` near zero and one, `k == 0`, fractional and large `k`, lower- and upper-tail CDF/quantile round trips, parameter-estimation helper outputs, and policy behavior on endpoint probabilities. Header-only build coverage comes from template instantiation. No build or test command was run for this report.
