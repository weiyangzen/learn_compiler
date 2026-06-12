# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_bessel.hpp

## Purpose
This header provides Bessel-function approximations for confluent hypergeometric `1F1`, primarily the A&S/DLMF 13.3.6 and 13.3.7 expansions. These methods cover parameter regions where direct series, recurrence, or asymptotic methods are unstable or expensive.

## Important APIs/Data Structures
Important APIs are `hypergeometric_1F1_is_tricomi_viable_positive_b`, `hypergeometric_1F1_AS_13_3_7_tricomi`, `hypergeometric_1F1_AS_13_3_6`, and `cyl_bessel_i_large_x_scaled`. Term generators include `hypergeometric_1F1_AS_13_3_7_tricomi_series`, `cyl_bessel_i_large_x_sum`, and `hypergeometric_1F1_AS_13_3_6_series`. The series types cache 64 Bessel values and use Bessel recurrence iterators for efficiency.

## Control Flow
The Tricomi 13.3.7 path builds a gamma/exponential prefix, then sums a Bessel-J or Bessel-I backed series. Its cache refill computes or recurs Bessel values, normalizes them against prior cache values, and retries/falls back if underflow, overflow, NaN, or cancellation is detected. The 13.3.6 path handles `b-a == 0` as `exp(z)`, otherwise sums an I-Bessel series, applies a gamma and power prefix, and adjusts `log_scaling`.

## Dependencies
It includes `boost/math/tools/series.hpp`, Bessel and Bessel iterator headers, Laguerre, and `hypergeometric_pFq_checked_series.hpp`. It depends on `hypergeometric_1F1_divergent_fallback`, policies, `lltrunc`, finite checks, and Boost.Math tools.

## Integration Points
Large-parameter dispatchers such as `hypergeometric_1F1_large_abz` call these approximations. The methods cooperate with the common `log_scaling` convention and can fall back to divergent handling when precision is lost.

## Risks
Bessel recurrence normalization near roots is fragile, especially for negative orders. Several paths intentionally raise evaluation errors to trigger fallback, which means exception policy materially changes behavior. The code contains unused archived expansions under `#if 0`, so only active paths should be considered reliable.

## Test/Build Signals
Tests need coverage for positive and negative Bessel arguments, `b == 2a` fallback, `b-a == 0`, large `z`, large order, and no-exception policies. Accuracy should be compared against high-precision references and dispatcher tests should confirm fallback paths recover from Bessel underflow/cancellation.
