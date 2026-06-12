# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/uniform.hpp

## Purpose

This header implements Boost.Math's continuous uniform distribution on a finite interval. It provides a templated `uniform_distribution<RealType, Policy>` with lower and upper bounds, plus standard density, distribution, inverse distribution, complement, summary statistic, and entropy APIs.

## Important APIs and Data Structures

- `uniform_distribution<RealType, Policy>` stores `m_lower` and `m_upper`.
- `uniform` is the `double` convenience typedef.
- Public accessors are `lower()` and `upper()`.
- Validation helpers in `detail` check finite lower, finite upper, finite `x`, and `lower < upper`.
- Distribution APIs include `range`, `support`, `pdf`, `cdf`, `quantile`, complemented `cdf`, complemented `quantile`, `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction stores the interval bounds and validates that they are finite and ordered. `range` returns finite numeric max bounds rather than infinities, while `support` returns the actual distribution interval.

The `pdf` function validates parameters and finite `x`, returns zero outside `[lower, upper]`, and returns `1 / (upper - lower)` inside the closed interval. The `cdf` function validates inputs, returns zero below the lower bound, one above the upper bound, and linearly interpolates inside the interval. The complemented CDF returns one below the lower bound, zero above the upper bound, and `(upper - x) / (upper - lower)` inside the interval.

The direct `quantile` validates the probability, returns exact lower and upper endpoints for probabilities 0 and 1, and otherwise evaluates `p * (upper - lower) + lower`. The complemented quantile validates the complement probability, returns upper for `q == 0`, lower for `q == 1`, and otherwise evaluates `upper - q * (upper - lower)`.

Summary functions are closed form: mean and median are the midpoint, variance is squared width divided by 12, mode arbitrarily returns the lower bound because every point in the interval is a mode, skewness is zero, excess kurtosis is `-6/5`, kurtosis adds 3, and entropy is `log(upper - lower)`.

## Dependencies

The file depends on Boost.Math config, tuple/pair support, promotion utilities, distribution forward declarations, common error handling, and complement wrappers. It uses policy-controlled error handling for non-finite bounds, non-finite `x`, invalid interval ordering, and invalid probabilities.

## Integration Points

The distribution follows the standard Boost.Math header-only distribution pattern with free functions in `boost::math`, `value_type` and `policy_type` typedefs, C++ deduction guides, complement overloads, and end-of-file inclusion of `derived_accessors.hpp`. It is a simple finite-support distribution with no dependence on special functions.

## Risks

All bounds and query values must be finite; infinities are domain errors despite a top-level TODO noting incomplete infinity handling. Returning the lower bound as `mode` is an arbitrary convention for a flat density and may not match caller expectations if they expect a set-valued mode. The PDF includes both endpoints as inside support, which is conventional for a continuous distribution but may matter for exact endpoint tests. Generic code should expect policy-dependent behavior for invalid intervals and invalid probabilities.

## Test/Build Signals

Tests should cover default `[0, 1]` behavior, shifted/scaled intervals, exact endpoint quantiles, complement CDF and quantile consistency, outside-support PDF/CDF values, and summary statistics. Invalid lower/upper ordering, non-finite inputs, and invalid probabilities should be checked under the active Boost.Math error policy. Build coverage should verify deduction guides and derived accessor integration.
