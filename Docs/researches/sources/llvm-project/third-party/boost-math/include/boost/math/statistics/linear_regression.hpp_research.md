# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/linear_regression.hpp

## Purpose
This header implements simple ordinary least squares for one independent variable, optionally returning coefficient of determination.

## Important APIs/Data Structures
- Public APIs: `simple_ordinary_least_squares(x, y)` and `simple_ordinary_least_squares_with_R_squared(x, y)`.
- Return types are `std::pair<intercept, slope>` and `std::tuple<intercept, slope, R_squared>`.
- Integral container values are promoted to `double`; non-integral values use the value type.

## Control Flow
The implementation validates at least two samples and matching container sizes. It computes means and covariance through `means_and_covariance`, computes variance of `x`, rejects non-positive independent-variable variance, then derives slope as `cov_xy / var_x` and intercept as `mu_y - slope * mu_x`. The R-squared variant loops over residuals and total deviation from `mu_y`, returning `1` for constant `y`.

## Dependencies
It includes standard math, algorithm, utility, tuple, stdexcept, type-trait headers and depends on `boost/math/statistics/univariate_statistics.hpp` and `boost/math/statistics/bivariate_statistics.hpp`.

## Integration Points
This is a thin public layer over the univariate and bivariate statistics APIs. It participates in the same type-promotion behavior and namespace as the rest of `boost::math::statistics`.

## Risks
The APIs require random-access containers with `.size()` and `operator[]`, not just generic ranges. The covariance routine can throw for mismatched iterator ranges, but this wrapper checks sizes first. Constant `x` throws; constant `y` reports perfect R-squared, which is mathematically conventional for zero total variation but may surprise callers. No explicit NaN filtering is performed.

## Test/Build Signals
Tests should cover exact line data, noisy data with known coefficients, integral input promotion, mismatched sizes, one-sample input, constant `x`, constant `y`, and interaction with bivariate statistics under execution-compatible builds.
