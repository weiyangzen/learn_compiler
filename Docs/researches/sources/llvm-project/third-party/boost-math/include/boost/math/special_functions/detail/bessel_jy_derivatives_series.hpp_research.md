# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_jy_derivatives_series.hpp

## Purpose
This header implements small-argument series for derivatives of fractional-order Bessel functions `J'_v(x)` and `Y'_v(x)`. It is used where direct recurrence or generic formulas would lose precision near zero.

## Important APIs/Data Structures
The exported detail APIs are `bessel_j_derivative_small_z_series(T v, T x, const Policy& pol)` and `bessel_y_derivative_small_z_series(T v, T x, const Policy& pol)`. Summation functors include `bessel_j_derivative_small_z_series_term`, `bessel_y_derivative_small_z_series_term_a`, and `_term_b`; each tracks term index `N`, order `v`, multiplier, and current term.

## Control Flow
The J derivative path builds a prefix involving `(x/2)^(v-1)`, `tgamma(v+1)`, and an extra `1/2`, switching to logarithms for large order. It sums differentiated power-series terms with `tools::sum_series`. The Y derivative path computes a dominant negative-gamma term and a secondary reflected term, switching to logarithmic gamma/power expressions when direct evaluation risks overflow. It uses a scale variable to postpone overflow and policy errors when limits are exceeded.

## Dependencies
The header includes `<cmath>` and `<cstdint>` directly, but depends on Boost.Math gamma, constants, tools, policy, and `cos_pi` helpers supplied by surrounding includes.

## Integration Points
Derivative implementation code can select these helpers for `x` near zero and non-integer order. The formulas align with the non-derivative small-`z` series in `bessel_jy_series.hpp`.

## Risks
The Y derivative series is only useful when the secondary term is small relative to the first; otherwise cancellation can dominate. Scaling and log-domain branches are sensitive to overflow thresholds and sign handling from `lgamma`.

## Test/Build Signals
Tests should cover very small `x`, non-integer `v`, `v == 0` for the J derivative iterator special case, large `v` log-domain branches, and overflow-policy behavior. Derivative recurrence identities provide cross-checks.
