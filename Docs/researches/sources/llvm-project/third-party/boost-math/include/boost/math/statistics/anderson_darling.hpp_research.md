# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/anderson_darling.hpp

## Purpose
This header computes the Anderson-Darling normality statistic for sorted sample data against a normal distribution with either supplied or estimated mean and standard deviation.

## Important APIs/Data Structures
- Public API: `anderson_darling_normality_statistic(RandomAccessContainer const& v, value_type mu = NaN, value_type sd = NaN)`.
- The function uses `RandomAccessContainer::value_type` as `Real`.
- It defines a no-promotion Boost.Math policy for `erfc` evaluations.

## Control Flow
If `mu` is NaN, the sample mean is computed; if `sd` is NaN, sample variance is computed and square-rooted. The function evaluates analytic left-tail, right-tail, and interval contributions to the Anderson-Darling integral using `erfc` and `log`. It validates sorted order inside the interval loop and returns infinity when tail probabilities underflow to zero.

## Dependencies
It includes `<cmath>`, `<algorithm>`, `boost/math/statistics/univariate_statistics.hpp`, and `boost/math/special_functions/erf.hpp`. It depends on `mean`, `sample_variance`, `erfc`, and Boost policy types.

## Integration Points
This is part of `boost::math::statistics` and layers directly on univariate statistics. It expects callers to provide sorted random-access data and is suitable as a statistic-only primitive for higher-level goodness-of-fit workflows.

## Risks
The input must be non-empty and sorted, but the first element is read before the sortedness loop can catch empty input. Passing an unsorted vector may perform some work before throwing. Very small or zero `sd` can produce infinities or divisions by zero. The use of exact NaN defaults means user-supplied NaNs select automatic estimation, while other invalid values are not explicitly rejected.

## Test/Build Signals
Tests should cover sorted normal samples, explicitly supplied versus inferred `mu`/`sd`, unsorted inputs, constant inputs, empty inputs, and tail-underflow cases. Build signals are ordinary header-only compilation with the no-promotion error-function policy.
