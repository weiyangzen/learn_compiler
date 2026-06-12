# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_series.hpp

## Purpose
This header provides generic Taylor-series term generators and summation wrappers for low-order generalized hypergeometric functions, plus a scaled and summit-aware `1F1` generic series implementation.

## Important APIs/Data Structures
`hypergeometric_pFq_generic_series_term<T,p,q>` is specialized for `0F1`, `1F0`, `1F1`, `1F2`, `2F0`, and `2F1`. Wrappers include `hypergeometric_0F1_generic_series`, `hypergeometric_1F0_generic_series`, `hypergeometric_1F1_generic_series`, `hypergeometric_1F2_generic_series`, `hypergeometric_2F0_generic_series`, and `hypergeometric_2F1_generic_series`. `log_pochhammer` computes logarithmic rising factorials with sign handling.

## Control Flow
Simple wrappers instantiate the appropriate term generator and call `tools::sum_series` through `sum_pFq_series`. The `1F1` generic series is more elaborate: it detects possible summit locations by solving quadratic term-ratio equations, may jump directly to the largest term using logarithmic Pochhammer reconstruction, sums forward with dynamic rescaling, then optionally sums backward and fills missed early terms when a minima was skipped. It updates a caller-owned `log_scaling`.

## Dependencies
It includes `<cmath>`, `<cstdint>`, `boost/math/tools/series.hpp`, gamma, truncation, and policy error handling.

## Integration Points
This is the basic series backend used by many other hypergeometric detail headers. `hypergeometric_pFq_checked_series.hpp` also depends on `log_pochhammer` from this file.

## Risks
The generic term generators do not locally validate denominator poles. The summit-jump path in `1F1` is numerically complex and assumes `z` has a log-valid sign in the reconstructed term. Scaling arithmetic must remain synchronized between `sum`, `term`, and `log_scaling`.

## Test/Build Signals
Tests should instantiate every supported `(p,q)` specialization and compare against high-precision references. For `1F1`, force ordinary direct summation, summit jump, backward fill, small-`a` delayed convergence, and max-iteration errors. `log_pochhammer` needs negative-argument sign tests and comparisons with direct rising factorials where finite.
