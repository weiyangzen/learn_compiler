# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/negative_binomial.hpp

## Purpose

This header implements Boost.Math's negative binomial distribution, modeling the number of failures before a fixed positive number of successes in Bernoulli trials. It provides the distribution type, validation helpers, probability functions, inverse probability functions, moments, and several confidence/trial-bound helpers. Although the mathematical distribution is discrete, the implementation accepts real-valued `k` because its core formulas use continuous incomplete beta functions.

## Important APIs/Data Structures

- `boost::math::negative_binomial_distribution<RealType, Policy>` stores `m_r` successes and `m_p` success fraction, exposes `successes()` and `success_fraction()`, and defines `value_type` plus `policy_type`.
- `boost::math::negative_binomial` aliases the double specialization.
- `negative_binomial_detail::check_successes`, `check_success_fraction`, `check_dist_and_k`, and `check_dist_and_prob` centralize policy-aware argument validation.
- Static helpers on the distribution include `find_lower_bound_on_p`, `find_upper_bound_on_p`, `find_minimum_number_of_trials`, and `find_maximum_number_of_trials`.
- Free functions implement `range`, `support`, `mean`, `mode`, `variance`, `skewness`, `kurtosis`, `kurtosis_excess`, `pdf`, `cdf`, complemented `cdf`, `quantile`, and complemented `quantile`.

## Control Flow

Construction validates `r > 0` and `0 <= p <= 1` through the detail checks, storing arguments even though invalid inputs are reported through policy machinery. `pdf` validates distribution parameters and failure count, then evaluates a beta-derivative identity equivalent to the negative binomial mass formula. `cdf` maps to `ibeta(r, k + 1, p)`, while complemented `cdf` maps to `ibetac(r, k + 1, p)` to avoid cancellation.

The quantile functions validate probabilities, handle endpoint cases explicitly, guard zero-success-fraction overflow cases, choose a Cornish-Fisher-style initial guess when conditions look favorable, and delegate final discrete inversion to `detail::inverse_discrete_quantile` using the policy's `discrete_quantile_type`. The static confidence/trial helpers invert incomplete beta functions such as `ibeta_inv`, `ibetac_inv`, `ibeta_inva`, and `ibetac_inva`.

## Dependencies

The header depends on Boost.Math configuration and numeric utilities, `boost/math/distributions/fwd.hpp`, `complement.hpp`, common distribution error handling, `boost/math/special_functions/beta.hpp`, `fpclassify.hpp`, `tools/roots.hpp`, `detail/inv_discrete_quantile.hpp`, and policy error handling. It ends by including `detail/derived_accessors.hpp`, which adds generic derived functions after the distribution-specific accessors are visible.

## Integration Points

The type participates in the Boost.Math distribution free-function interface via overloads in namespace `boost::math`. Complement support uses `complement(dist, value)` and `complemented2_type`. Quantile behavior is intentionally policy-sensitive because discrete distributions can round or adjust inverse results differently. The header also relies on beta special functions shared with binomial-like distributions, making changes here sensitive to common special-function contracts.

## Risks

The implementation permits non-integral `k`, which is documented but may surprise callers expecting strict discrete semantics. Endpoint parameters are delicate: `p == 0`, `p == 1`, and quantile probabilities at 0 or 1 have special behavior, including overflow signaling. The bound helper checks contain boolean combinations that are easy to misread, so edits should preserve existing policy-return behavior exactly. Quantile accuracy depends on initial-guess heuristics and `inverse_discrete_quantile`; regressions may appear only in extreme tails.

## Test/Build Signals

This is a header-only template component and is compiled through consumers that include Boost.Math distributions. Useful validation signals include compile coverage for construction and all free functions with several `Policy` configurations, numerical checks against known negative binomial values, discrete quantile policy tests, endpoint tests for `p`, `P`, `Q`, and `k`, and tail tests comparing `cdf` and complemented `cdf` without cancellation.
