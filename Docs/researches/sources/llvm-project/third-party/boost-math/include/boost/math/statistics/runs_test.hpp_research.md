# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/runs_test.hpp

## Purpose
This header implements Wald-Wolfowitz style runs tests above and below a threshold, including a convenience median-threshold variant.

## Important APIs/Data Structures
- `runs_above_and_below_threshold(v, threshold)` returns `(test_statistic, pvalue)`.
- `runs_above_and_below_median(v)` copies the input, computes the median, and delegates to the threshold API.
- Counts use `decltype(v.size())`; statistic computations use `RandomAccessContainer::value_type`.

## Control Flow
The threshold test rejects samples of size one or less, skips leading values equal to the threshold, handles all-threshold samples as `(NaN, 0)`, then counts above/below observations and run transitions while skipping values equal to the threshold. It computes expected runs and variance, handles zero-variance pathological limits, then computes a two-sided normal p-value. The median version copies because `median` mutates order through partial sorting.

## Dependencies
It includes standard math, algorithm, utility headers, `boost/math/statistics/univariate_statistics.hpp`, and `boost/math/distributions/normal.hpp`.

## Integration Points
It is part of `boost::math::statistics` and relies on univariate median for the median-based API plus Boost.Math normal distribution for p-values.

## Risks
The code intentionally ignores observations exactly equal to the threshold, so effective sample size can be much smaller than `v.size()`. No NaN handling is present. The median overload requires copying the full container and therefore needs copyability. For integer `Real`, divisions and return typing can be surprising even though many expressions cast to `Real`.

## Test/Build Signals
Tests should cover alternating data, grouped data, all values equal to threshold, leading threshold ties, median-threshold behavior without mutating the original, small samples, and two-sided p-value calculations against a reference package.
