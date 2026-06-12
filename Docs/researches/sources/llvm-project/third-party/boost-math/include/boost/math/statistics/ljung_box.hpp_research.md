# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/ljung_box.hpp

## Purpose
This header computes the Ljung-Box portmanteau statistic and p-value for autocorrelation in a time series.

## Important APIs/Data Structures
- Public APIs: `ljung_box(begin, end, lags = -1, fit_dof = 0)` and `ljung_box(container, lags = -1, fit_dof = 0)`.
- Return value is `std::pair<Q, pvalue>`.
- The internal autocorrelation accumulator is `std::vector<Real> r(lags + 1)`.

## Control Flow
The iterator overload validates `lags < n`, assigns a default `ceil(log(n))` when `lags == -1`, rejects non-positive lags, computes the sample mean, fills autocovariance-like lag sums, computes `Q = n(n+2) * sum(r[k]^2 / (r[0]^2(n-k)))`, then returns a chi-squared upper-tail p-value using `lags - fit_dof` degrees of freedom.

## Dependencies
It includes standard math, iterator, utility headers, `boost/math/distributions/chi_squared.hpp`, and `boost/math/statistics/univariate_statistics.hpp`.

## Integration Points
The function uses Boost.Math distributions for p-values and univariate statistics for the mean. It is exposed directly in `boost::math::statistics`.

## Risks
Random-access iterators are required because the implementation uses `begin + i` and `it - i`. There is no explicit guard for `fit_dof >= lags`, which can create an invalid chi-squared distribution. Constant data makes `r[0]` zero and can lead to division by zero. Empty input reaches default lag logic and mean calculation with invalid assumptions.

## Test/Build Signals
Tests should cover white-noise examples, known autocorrelated series, explicit and default lag counts, invalid lags, invalid fit degrees of freedom, constant data, empty data, and container versus iterator overload equivalence.
