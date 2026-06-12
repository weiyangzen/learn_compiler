# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/signal_statistics.hpp

## Purpose
This deprecated tools header implements signal-oriented statistics, while directing users toward `<boost/math/statistics/signal_statistics.hpp>`. It covers sparsity, signal-to-noise ratios, and an M2M4 blind SNR estimator.

## Important APIs/data structures
- `absolute_gini_coefficient` and `sample_absolute_gini_coefficient` compute Gini values over absolute magnitudes.
- `hoyer_sparsity` computes an L1/L2 sparsity measure.
- `oracle_snr`, `oracle_snr_db`, `mean_invariant_oracle_snr`, and `mean_invariant_oracle_snr_db` compare a clean signal with a noisy signal.
- `m2m4_snr_estimator` and `_db` estimate SNR from second and fourth moments plus assumed signal/noise kurtosis.

## Control flow
The absolute Gini routine sorts the range by descending absolute value, then accumulates weighted magnitudes. Hoyer sparsity walks the range accumulating L1 and L2 norms, with separate branches for unsigned, integral, and floating/complex-like values. Oracle SNR loops over aligned signal containers, accumulating signal energy and error energy, with integral and complex specializations. The M2M4 estimator computes first four moments, forms quadratic equations for signal and noise powers, solves them through `quadratic_roots`, and returns the first positive signal/noise ratio that is physically consistent.

## Dependencies
It includes algorithms, iterators, Boost.Math assertions, complex type support, roots, the deprecated-header marker, and univariate statistics. It requires C++17 `if constexpr` unless in standalone configuration that already satisfies the requirement.

## Integration points
It calls `boost::math::tools::mean`, `first_four_moments`, and `quadratic_roots`. It accepts generic iterator ranges and containers, making it usable by tests and analysis utilities without a dedicated signal type.

## Risks
Several range overloads mutate their input by sorting. Assertions guard empty or mismatched inputs, but release builds may not provide strong runtime validation. Integral energy accumulation can overflow before conversion in expressions like `signal[i]*signal[i]`. M2M4 can legitimately return NaN for incompatible moment/kurtosis combinations and is not implemented for unsupported types.

## Test/build signals
Tests should verify zero-signal NaN/infinity cases, complex SNR, mutation behavior of Gini calls, integer overflow-sensitive inputs, default and non-default M2M4 kurtosis values, and C++17 build gating.
