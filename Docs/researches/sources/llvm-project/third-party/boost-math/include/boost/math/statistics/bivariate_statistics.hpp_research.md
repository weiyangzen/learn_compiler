# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/bivariate_statistics.hpp

## Purpose
This header provides numerically stable bivariate summary statistics: paired means plus covariance, covariance alone, and Pearson correlation coefficient. It supports sequential execution and optional C++ execution-policy overloads.

## Important APIs/Data Structures
- Public APIs: `means_and_covariance`, `covariance`, and `correlation_coefficient`.
- Sequential implementations return internal tuples carrying means, covariance accumulators, variances, correlation, and count.
- `BOOST_MATH_EXEC_COMPATIBLE` enables overloads accepting execution policies and parallel implementations using `std::future` and `std::thread`.
- Integral input types are promoted to `double`; non-integral types preserve the container value type.

## Control Flow
Sequential covariance uses a single-pass recurrence over paired iterators and throws if ranges end at different times. Sequential correlation tracks running means, centered sums `Qu`/`Qv`, covariance, and clamps the final coefficient into `[-1, 1]`. Parallel paths choose a thread count from benchmark-derived thresholds, compute chunk summaries asynchronously, then merge partial results using stable pairwise-combination formulas.

## Dependencies
The header uses standard iterator, tuple, vector, algorithm, math, type-trait, future, and thread facilities plus `boost/math/tools/assert.hpp` and `boost/math/tools/config.hpp`.

## Integration Points
It is included by `linear_regression.hpp` and can be consumed directly as `boost::math::statistics`. The execution-policy overloads mirror the univariate statistics style and fall back to sequential behavior for `std::execution::seq`.

## Risks
Empty inputs are not guarded before dereferencing the first element in sequential implementations. The parallel correlation merge appears to assign the merged `Qv` value into `Qv_b` rather than `Qv_a`, which can corrupt final correlation under parallel execution. Asynchronous chunking uses `std::next` and assumes forward iteration can advance by the computed chunk size. Constant datasets intentionally return NaN for correlation.

## Test/Build Signals
Tests should cover equal and unequal range lengths, empty input, integral promotion, constant vectors, known covariance/correlation examples, numerical stability with large offsets, and sequential versus parallel agreement. Build signals should include both with and without `BOOST_MATH_EXEC_COMPATIBLE`.
