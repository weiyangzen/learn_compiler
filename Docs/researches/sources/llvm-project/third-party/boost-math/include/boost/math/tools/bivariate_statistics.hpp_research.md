# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/bivariate_statistics.hpp

## Purpose
This deprecated header provides older `boost::math::tools` bivariate statistics APIs for covariance and correlation, forwarding users conceptually toward `boost/math/statistics/bivariate_statistics.hpp`.

## Important APIs/Data Structures
- Deprecated header marker: `BOOST_MATH_HEADER_DEPRECATED("<boost/math/statistics/bivariate_statistics.hpp>")`.
- Public APIs in `boost::math::tools`: `means_and_covariance`, `covariance`, and `correlation_coefficient`.
- Return values are a tuple for means/covariance and scalar values for covariance/correlation.

## Control Flow
The functions assert equal nonzero sizes, initialize running means from the first element, and iterate indexed containers to update covariance or correlation accumulators. Correlation returns NaN if either input is constant and clamps the final coefficient to `[-1, 1]`.

## Dependencies
It includes standard iterator, tuple, limits, Boost assert, and Boost deprecated-header support.

## Integration Points
This is a compatibility surface for older code using `boost::math::tools`. Newer code should use the statistics namespace version, which has broader overloads and optional execution-policy support.

## Risks
The header is deprecated and less featureful than the replacement. It assumes containers support `size`, `operator[]`, and value-type arithmetic. Preconditions are asserts, not exceptions. It uses `sqrt` without including `<cmath>` directly in this file, relying on transitive availability.

## Test/Build Signals
Compile tests should ensure deprecation warnings are acceptable and legacy APIs still work. Behavioral tests should compare with `boost::math::statistics` for simple covariance/correlation cases, constants, mismatched sizes, and integral inputs.
