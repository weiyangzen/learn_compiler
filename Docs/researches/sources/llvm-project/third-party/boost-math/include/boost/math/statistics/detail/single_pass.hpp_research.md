# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/detail/single_pass.hpp

## Purpose
This internal header supplies the single-pass numerical kernels used by univariate statistics: mean, variance, first four moments, skewness, Gini coefficient, and mode.

## Important APIs/Data Structures
- `mean_sequential_impl`, `variance_sequential_impl`, `first_four_moments_sequential_impl`, `skewness_sequential_impl`, `gini_coefficient_sequential_impl`, and `mode_impl`.
- Thread-enabled helpers include `first_four_moments_parallel_impl` and `gini_coefficient_parallel_impl`.
- Tuple return types encode moment values and counts; callers choose tuple element types to control promotion.
- `std::valarray` is used for four-lane mean accumulation.

## Control Flow
Sequential functions use stable online update formulas for mean, variance, and higher moments. Parallel functions choose a thread count from benchmark-derived thresholds, calculate chunk summaries with `std::async`, and merge partial moments. Gini helpers assume sorted input and compute numerator/denominator contributions; mode walks runs of equal sorted values and emits all maximal-frequency values.

## Dependencies
It includes Boost config/assert helpers plus standard tuple, iterator, type-trait, math, algorithm, valarray, stdexcept, functional, vector, future, and thread support.

## Integration Points
`univariate_statistics.hpp` is the main wrapper layer that exposes these kernels as public APIs and controls integral promotion, sorting, and execution-policy dispatch.

## Risks
Several kernels dereference `first` before checking for empty ranges, relying on public wrappers to validate. Parallel moment merging updates `M2_a` before using it in later `M3_a`/`M4_a` expressions, so formula ordering should be regression-tested carefully. Parallel Gini is present but public code comments say it is currently broken and disabled in the wrapper. Mode assumes sorted input or random-access sort support.

## Test/Build Signals
Tests should compare online kernels to two-pass reference calculations, stress large-offset data, empty and one-element ranges, constant data, sorted versus unsorted mode inputs, and sequential/parallel equivalence. Build signals include `BOOST_MATH_HAS_THREADS` on and off.
