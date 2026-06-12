# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/univariate_statistics.hpp

## Purpose
This deprecated tools header implements univariate descriptive statistics while directing users toward `<boost/math/statistics/univariate_statistics.hpp>`. It supports means, variances, moments, quantiles, Gini coefficients, and median absolute deviation.

## Important APIs/data structures
- `mean`, `variance`, `sample_variance`, `skewness`, `first_four_moments`, `kurtosis`, and `excess_kurtosis` operate on forward iterators or containers.
- `median`, `gini_coefficient`, `sample_gini_coefficient`, and `median_absolute_deviation` require mutable random-access ranges.
- `first_four_moments` returns a `std::tuple` of mean, variance-like second moment, third moment, and fourth moment.

## Control flow
Mean uses an online update for integral and forward-iterator inputs, with a four-lane random-access path intended for vectorization. Variance uses Higham's online recurrence. Skewness and first-four-moment functions use online central-moment recurrences. Kurtosis divides the fourth moment by the squared second moment, with a zero-variance shortcut. Median and median absolute deviation use `std::nth_element`; Gini sorts the range and accumulates weighted values.

## Dependencies
The header includes algorithms, iterators, tuple, Boost.Math assertions, deprecated-header marker, standalone detection, and optional Boost config. It requires C++17 `if constexpr` unless the build configuration bypasses that check.

## Integration points
Signal statistics calls `mean` and `first_four_moments`. Container overloads make the functions convenient for tests and examples, but mutable algorithms expose in-place behavior to callers.

## Risks
Several functions mutate input ranges through `sort` or `nth_element`. Assertions guard empty ranges and small sample counts but may not be active in all builds. Integral paths convert to `double`, which can lose precision for very large integers. `median_absolute_deviation` defaults the center to quiet NaN, which is unsuitable for non-floating `Real` types. The even-size median formula `(*middle + *(middle+1))/2` can overflow for integral values before division.

## Test/build signals
Tests should cover empty/singleton assertions, integral and floating outputs, random-access and forward-iterator means, constant-data skew/kurtosis, mutation of median/Gini/MAD inputs, even-size integral medians, and C++17 build gating.
