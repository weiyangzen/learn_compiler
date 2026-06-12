# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_pFq_checked_series.hpp

## Purpose
This header implements a robust checked generalized hypergeometric `pFq` series evaluator. It handles convergence domains, severe cancellation, scaling, denominator-parameter crossings, and special `1F1` summit behavior.

## Important APIs/Data Structures
`set_crossover_locations(aj,bj,z,crossover_locations)` identifies term peaks or denominator crossings. The core overload `hypergeometric_pFq_checked_series_impl(Seq,Seq,z,pol,termination,log_scale)` returns `(result, abs_result)`. The simpler overload returns just the checked result, and `hypergeometric_1F1_checked_series_impl(a,b,z,pol,log_scale)` adapts scalar `1F1` parameters. `iteration_terminator` provides max-iteration stopping.

## Control Flow
The evaluator first enforces convergence rules for `p > q`, including `1F0` analytic inversion for `|z| > 1`. It sums terms while dynamically rescaling result, absolute sum, and current term. If denominator parameters cross the origin or a `1F1` series has later peaks, it jumps to crossover terms using logarithmic Pochhammer values, sums forward and backward around each crossover, and merges locally scaled partial sums. It tracks absolute sums to detect cancellation and raises evaluation errors when too few correct bits remain.

## Dependencies
It includes `<array>`, `<cstdint>`, gamma, `expm1`, and `hypergeometric_series.hpp`. It relies on policies, `log_pochhammer`, `lgamma`, `itrunc`, `lltrunc`, and Boost.Math tools.

## Integration Points
This is the defensive series backend for `hypergeometric_pFq` and for `1F1` fallback/recurrence seed values. Several specialized `1F1` headers call the scalar wrapper when other methods are unsuitable.

## Risks
The algorithm is complex and highly sensitive to scaling arithmetic. `BOOST_MATH_PFQ_MAX_B_TERMS` limits denominator parameter count, so callers with many `b` terms hit policy domain errors. Crossover handling uses logarithmic reconstruction and sign tracking, which is fragile near zeros and negative integers.

## Test/Build Signals
Tests should include convergence-domain errors, `1F0 |z| > 1`, `p == q+1` at `|z| == 1`, negative integer numerator termination, negative integer denominator errors, cancellation diagnostics, and multiple denominator crossovers. High-precision comparisons should target both ordinary summation and crossover jump paths.
