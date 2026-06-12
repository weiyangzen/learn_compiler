# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/triangular.hpp

## Purpose

This header implements Boost.Math's triangular distribution over a finite interval with lower bound, mode, and upper bound. It provides a templated `triangular_distribution<RealType, Policy>` and the standard distribution operations for finite-support triangular densities.

## Important APIs and Data Structures

- `triangular_distribution<RealType, Policy>` stores `m_lower`, `m_mode`, and `m_upper`.
- `triangular` is the `double` convenience typedef.
- Public accessors are `lower()`, `mode()`, and `upper()`.
- Validation helpers in `detail` check finite lower, mode, upper, finite `x`, `lower < upper`, and `lower <= mode <= upper`.
- Distribution APIs include `range`, `support`, `pdf`, `cdf`, `quantile`, complemented `cdf`, complemented `quantile`, `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction stores the three parameters and validates them with `detail::check_triangular`. The `pdf` path revalidates parameters and finite `x`, returns zero outside support, handles endpoint cases specially when the mode equals an endpoint to avoid division by zero, and then evaluates the rising or falling linear density depending on whether `x <= mode`.

The `cdf` path validates inputs, returns zero below or at the lower bound and one above or at the upper bound, then applies the left quadratic formula up to the mode or the right-tail formula above the mode. The complemented CDF mirrors these branches and returns survivor probabilities directly to avoid unnecessary subtraction in the right branch.

The direct `quantile` validates probability, returns exact endpoints for `p == 0` or `p == 1`, computes the split probability `(mode - lower) / (upper - lower)`, and selects the left or right square-root inverse formula. Complemented `quantile` maps the complement probability to `p = 1 - q`, returns reversed endpoints for `q == 0` and `q == 1`, and uses analogous inverse formulas.

Moment and summary functions are closed form: mean is `(lower + upper + mode) / 3`, variance is the standard quadratic expression divided by 18, median depends on whether the mode lies above or below the interval midpoint, skewness uses the corrected triangular skewness formula, kurtosis is `12/5`, excess kurtosis is `-3/5`, and entropy is `1/2 + log((upper - lower) / 2)`.

## Dependencies

The file depends on Boost.Math config, tuple/pair support, type promotion, distribution forward declarations, `expm1.hpp`, common distribution error handling, complement wrappers, and constants. It uses policy-controlled domain errors for invalid finite parameters, invalid ordering, invalid mode placement, and invalid probabilities.

## Integration Points

The distribution participates in Boost.Math's standard free-function distribution API. Complement support uses `complemented2_type`, and the end-of-file `derived_accessors.hpp` include enables generic derived accessors once the distribution-specific APIs are available. The implementation is self-contained apart from Boost.Math validation, constants, and policy machinery.

## Risks

Endpoint modes are valid but require explicit branches to avoid division by zero; any refactor of `pdf`, `cdf`, or `quantile` must preserve these degenerate triangular cases. All parameters and `x` must be finite, so unlike infinite-support distributions this header treats infinities as domain errors. The complemented quantile path contains an unused local variable `s`, which is harmless but could confuse future maintenance. The variance function uses a function-name string that says `mean`, which affects diagnostics rather than computation.

## Test/Build Signals

Tests should cover the default `(-1, 0, 1)` distribution, endpoint modes at `lower` and `upper`, asymmetric modes, support boundaries, outside-support PDF/CDF values, complement consistency, and quantile round-trips. Moment tests should verify closed-form mean, variance, median, skewness, kurtosis, entropy, and invalid parameter diagnostics under the active policy.
