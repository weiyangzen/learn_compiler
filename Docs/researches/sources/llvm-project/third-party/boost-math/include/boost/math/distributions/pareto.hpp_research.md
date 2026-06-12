# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/pareto.hpp

## Purpose

This header implements Boost.Math's Pareto distribution. It defines the scale/shape distribution type, probability and quantile functions, log-CDF variants, moments with existence checks, entropy, and policy-aware validation.

## Important APIs/Data Structures

- `boost::math::pareto_distribution<RealType, Policy>` stores `m_scale` and `m_shape`.
- `boost::math::pareto` aliases the double specialization.
- Detail validation helpers are `check_pareto_scale`, `check_pareto_shape`, `check_pareto_x`, and `check_pareto`.
- Public accessors are `scale()` and `shape()`.
- Free functions implement `range`, `support`, `pdf`, `cdf`, `logcdf`, `quantile`, complemented `cdf`, complemented `logcdf`, complemented `quantile`, `mean`, `mode`, `median`, `variance`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction validates finite positive scale and shape. `pdf`, `cdf`, `logcdf`, and complement forms validate positive finite `x` and parameters, then return boundary values when `x <= scale`. The regular CDF uses `-powm1(scale / x, shape)` for better accuracy than direct `1 - pow(...)`; log CDF uses `log1p`.

Quantile validates probability, returns `scale` for the lower endpoint, raises overflow for the upper endpoint, and computes `scale / pow(1 - p, 1 / shape)`. Complemented quantile uses `scale / pow(q, 1 / shape)`. Moment functions validate parameters and enforce the known shape thresholds: mean is finite only for shape greater than one, variance greater than two, skewness greater than three, and kurtosis greater than four.

## Dependencies

The header includes Boost.Math config, tuple and numeric-limit helpers, distribution forward declarations, `complement.hpp`, common error handling, `powm1.hpp`, and `log1p.hpp`. It ends with `detail/derived_accessors.hpp` for generic distribution accessors.

## Integration Points

The Pareto type participates in the standard Boost.Math distribution interface with direct and complemented overloads. It uses policy error handling for invalid parameters and undefined moments. The support lower bound depends on the distribution scale, while range remains the broad permissible positive domain.

## Risks

Shape-threshold behavior is important: returning finite values where moments are undefined would be a semantic bug. `mean` returns `max_value<RealType>()` for shape less than or equal to one rather than raising an error, which differs from the later moment functions and should be preserved unless intentionally changed. Tail quantiles can overflow for probabilities close to one or complemented probabilities close to zero. The functions reject `x <= 0`, even though PDF/CDF boundary semantics for `x < scale` are otherwise simple.

## Test/Build Signals

Tests should cover boundary `x == scale`, `x < scale`, large `x`, regular and complemented CDF/log-CDF accuracy, quantile endpoint behavior, moment threshold errors, entropy, and constructor validation. Header-only build coverage should instantiate both default and custom policy specializations.
