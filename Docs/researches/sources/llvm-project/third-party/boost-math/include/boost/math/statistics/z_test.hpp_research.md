# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/z_test.hpp

## Purpose
This header implements one-sample and two-sample z-tests returning test statistics and two-sided p-values.

## Important APIs/Data Structures
- Public APIs: `one_sample_z_test` and `two_sample_z_test`.
- Overloads accept precomputed summaries, iterator ranges, or containers.
- Integral input values are promoted to `double`; non-integral values retain their type.
- Return type is `std::pair<statistic, pvalue>`.

## Control Flow
One-sample range overloads compute mean and sample variance, then delegate to the summary overload. Two-sample range overloads compute mean and sample variance for each sample, then delegate to the summary overload. The summary implementations compute a z statistic and use a two-sided normal CDF branch based on the sign of the statistic.

## Dependencies
It includes `boost/math/distributions/normal.hpp`, `boost/math/statistics/univariate_statistics.hpp`, and standard iterator, type-trait, utility, and math headers.

## Integration Points
The header is a hypothesis-test layer over univariate summary functions and Boost.Math normal distribution support.

## Risks
The one-sample denominator uses `sample_variance / sqrt(sample_size)`, which is dimensionally different from the usual `sqrt(variance / n)` standard error. The normal distribution is constructed with `sample_size - 1` or `size_1 + size_2 - 1` as the first constructor argument, which is the distribution mean parameter, not degrees of freedom. Small sample sizes and zero variance are not explicitly guarded.

## Test/Build Signals
Tests should compare statistics and p-values with reference z-test formulas, especially for one-sample denominator behavior and distribution centering. Cover precomputed and range/container overloads, integral promotion, zero variance, small samples, and two-sample unequal sizes.
