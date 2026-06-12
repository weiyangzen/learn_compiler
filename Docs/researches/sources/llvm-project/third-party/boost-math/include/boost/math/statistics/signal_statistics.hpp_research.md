# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/signal_statistics.hpp

## Purpose
This header provides signal-oriented statistics: absolute Gini coefficients, Hoyer sparsity, oracle signal-to-noise ratios, mean-invariant SNR, and an M2M4 SNR estimator.

## Important APIs/Data Structures
- Public APIs include `absolute_gini_coefficient`, `sample_absolute_gini_coefficient`, `hoyer_sparsity`, `oracle_snr`, `oracle_snr_db`, `mean_invariant_oracle_snr`, `mean_invariant_oracle_snr_db`, `m2m4_snr_estimator`, and `m2m4_snr_estimator_db`.
- APIs are iterator- or container-based depending on operation.
- Complex support is detected with `boost::math::tools::is_complex_type`.

## Control Flow
Absolute Gini sorts samples by absolute value in descending order and computes a normalized weighted sum. Hoyer sparsity computes L1/L2 norms and applies the Hoyer formula, specializing unsigned and integral returns. Oracle SNR loops over signal and noisy signal, accumulating signal power and noise power with special handling for zero denominators. M2M4 estimates second and fourth moments, solves candidate signal/noise quadratic equations, and returns the first positive feasible SNR or NaN.

## Dependencies
It includes standard algorithm/iterator, Boost assert, complex traits, quadratic roots, and univariate statistics. It also requires C++17 `if constexpr` outside standalone mode.

## Integration Points
The header is in `boost::math::statistics` but its include guard name says `BOOST_MATH_TOOLS_SIGNAL_STATISTICS_HPP`, reflecting its numerical-tools heritage. It integrates with univariate moments and Boost root utilities.

## Risks
Several APIs mutate input order by sorting ranges in place. Assertions enforce minimum sizes and shape compatibility only when asserts are active. Hoyer sparsity can divide by zero for all-zero vectors. `oracle_snr` has separate real, integral, and complex branches that may differ subtly. M2M4 often returns NaN by design when the quadratic feasibility checks fail.

## Test/Build Signals
Tests should cover real, integral, unsigned, and complex containers; all-zero signals; identical signal/noisy signal; sorted mutation behavior; dB conversions; and M2M4 known cases plus failure-to-NaN cases. Build coverage should verify C++17 requirements and standalone versus non-standalone configuration.
