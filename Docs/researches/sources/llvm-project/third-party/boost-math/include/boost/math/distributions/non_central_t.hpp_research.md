# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/non_central_t.hpp

## Purpose

This header implements Boost.Math's non-central Student t distribution. It provides the public distribution, CDF/PDF/quantile calculations, moments, mode search, and several internal algorithms that switch between series, hypergeometric, approximation, reflection, and numerical integration paths.

## Important APIs/Data Structures

- `boost::math::non_central_t_distribution<RealType, Policy>` stores degrees of freedom `v` and non-centrality `ncp`.
- `boost::math::non_central_t` aliases the double specialization.
- Detail algorithms include `non_central_t2_p`, `non_central_t2_q`, `non_central_t_cdf`, `non_central_t_quantile`, `non_central_t_pdf_integral`, `non_central_t_pdf_hypergeometric`, `non_central_t2_pdf`, `non_central_t_pdf`, and moment helpers `mean`, `variance`, `skewness`, and `kurtosis_excess`.
- Public free functions implement `range`, `support`, `mode`, `mean`, `variance`, `skewness`, `kurtosis_excess`, `kurtosis`, `pdf`, `cdf`, complemented `cdf`, `quantile`, and complemented `quantile`.
- Disabled `#if 0` blocks contain parameter-finding helpers for degrees of freedom and non-centrality; they are intentionally not public behavior because multiple answers can exist.

## Control Flow

Construction validates positive degrees of freedom and validates `lambda * lambda` as the non-centrality quantity for common checks. Moment functions validate parameters and enforce existence thresholds: mean requires `v > 1`, variance `v > 2`, skewness `v > 3`, and kurtosis `v > 4`.

`cdf` handles infinite degrees of freedom as a normal distribution centered at the non-centrality parameter, uses the central Student t distribution when non-centrality is zero, and otherwise delegates to `detail::non_central_t_cdf`. Complemented CDF mirrors this with upper-tail handling. `pdf` validates `t`, routes infinite degrees of freedom to a normal PDF, special-cases `t` near zero, approximates by a shifted Student t when non-centrality is tiny relative to degrees of freedom, uses a hypergeometric formula when the series summit is small, and otherwise falls back to transformed non-central beta recurrences or expensive `exp_sinh` integration after cancellation. Quantile uses a normal approximation for large or sufficiently high degrees of freedom, corrects the sign of the starting guess by evaluating the CDF at zero, then calls `generic_quantile`.

## Dependencies

The header depends on distribution forward declarations, `non_central_beta.hpp`, `normal.hpp`, `students_t.hpp`, `detail/generic_quantile.hpp`, truncation helpers, hypergeometric series internals, and `boost/math/quadrature/exp_sinh.hpp`. It also relies on common policy normalization, checked narrowing, gamma ratios, beta derivatives, and `derived_accessors.hpp`.

## Integration Points

The implementation integrates with central normal and Student t distributions for limiting and central cases. It also reuses non-central beta computations for transformed PDF/CDF terms and generic quantile infrastructure for inversion. Complement handling follows Boost.Math's `complement(dist, x)` convention. Numerical integration through `exp_sinh` is a reliability fallback for PDF cancellation rather than the main path.

## Risks

This is one of the most numerically complex distribution headers in the group. Series convergence, cancellation between hypergeometric terms, reflection for negative `t`, and fallback integration all carry performance and accuracy risks. There is an apparent infinite-degrees branch in lower-tail `cdf` that constructs and calls a normal CDF without returning its result, so that path deserves focused regression coverage. Moment helper behavior for infinite degrees of freedom includes special constants and should be checked against expected limiting normal behavior.

## Test/Build Signals

Tests should cover central fallback (`delta == 0`), infinite or very large degrees of freedom, small and large non-centrality, negative and positive `t`, PDF fallback regimes, CDF/complement consistency, quantile round trips, moment existence thresholds, and policy iteration failures. Build coverage should instantiate the header with default and non-default policies and include both direct and complemented distribution calls.
