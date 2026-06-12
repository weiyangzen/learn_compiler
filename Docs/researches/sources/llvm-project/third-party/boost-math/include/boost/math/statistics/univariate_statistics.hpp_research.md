# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/univariate_statistics.hpp

## Purpose
This header exposes univariate descriptive statistics: mean, variance, sample variance, mean plus sample variance, first four moments, skewness, kurtosis, excess kurtosis, median, Gini coefficients, median absolute deviation, interquartile range, and mode.

## Important APIs/Data Structures
- Public APIs have iterator and container overloads; under `BOOST_MATH_EXEC_COMPATIBLE`, many also accept an execution policy.
- Integral inputs are generally promoted to `double`; non-integral inputs preserve the value type.
- Random-access operations such as median, Gini, MAD, IQR, and mode may reorder data in place through `nth_element` or `sort`.
- `std::list<Real>` is used for mode-returning overloads without an output iterator.

## Control Flow
Execution-compatible builds dispatch sequential policies to detail single-pass kernels and non-sequential policies to reductions or parallel moment kernels. Non-execution builds provide C++11-compatible SFINAE overloads. Selection statistics use `nth_element`; Gini and mode sort when needed; sample variants scale population statistics by `n/(n-1)`.

## Dependencies
It includes `statistics/detail/single_pass.hpp`, Boost config/assert, standard algorithm, iterator, tuple, math, vector, type-trait, utility, numeric, and list headers. Execution-compatible builds include `<execution>`.

## Integration Points
This is the central statistics utility consumed by Anderson-Darling, Ljung-Box, runs tests, signal statistics, t/z tests, and linear regression. Its type-promotion and mutating-selection semantics propagate into those higher-level headers.

## Risks
Many APIs rely on assertions rather than exceptions for preconditions. Several container overloads take non-const references because they mutate order, which can surprise callers. The execution-compatible parallel skewness path divides by an extra `Real(2)` compared with the sequential formula and should be checked. Public Gini explicitly disables the parallel implementation because comments state it is broken. IQR excludes integral types with a static assertion.

## Test/Build Signals
Tests should cover all overload families, integral and floating types, empty and small ranges, constant data, sorted mutation, execution-policy parity, Gini sorting behavior, MAD with supplied and inferred centers, IQR sample-size classes, and mode with repeated ties. Build signals should include C++11 fallback and C++17 execution-compatible configurations.
