# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/chatterjee_correlation.hpp

## Purpose
This header computes Chatterjee's rank correlation coefficient for paired samples where the first sample is expected to be sorted.

## Important APIs/Data Structures
- Public APIs: `chatterjee_correlation(const Container& u, const Container& v)` and, when enabled, `chatterjee_correlation(exec, u, v)`.
- `detail::rank` from `statistics/detail/rank.hpp` converts the dependent variable to ranks.
- `detail::chatterjee_transform` sums absolute adjacent rank differences.
- Integral value types return `double`; non-integral types return the value type.

## Control Flow
The sequential implementation asserts that `u` is sorted, ranks `v`, sums adjacent rank changes, then computes `1 - 3 * sum / (n^2 - 1)`. Results numerically indistinguishable from `1` are treated as constant-response cases and return NaN. The parallel implementation uses policy-aware sortedness and rank calls, partitions the rank vector, computes transform partials asynchronously, and combines their sums.

## Dependencies
It uses standard integer, math, algorithm, iterator, vector, limits, utility, and type-trait headers; Boost assertion/config helpers; and `boost/math/statistics/detail/rank.hpp`. Optional parallel support uses `<execution>`, `<future>`, and `<thread>`.

## Integration Points
This header is in `boost::math::statistics` and relies on the internal rank helper. It is designed for callers that sort paired data externally by the independent variable and then pass aligned containers to the function.

## Risks
Sortedness is enforced with `BOOST_MATH_ASSERT_MSG`, so release builds may not reject unsorted `u`. There is no explicit size equality check between `u` and `v`; the implementation effectively operates on ranks of `v` and only uses `u` for sortedness. The rank helper removes duplicates and returns a result sized by unique values, so ties can affect `n` and indexing expectations. The parallel chunk boundaries intentionally overlap by one element, which needs careful regression coverage.

## Test/Build Signals
Tests should include sorted and unsorted independent variables, ties in `v`, constant `v`, integral inputs, small sample sizes, and sequential/parallel agreement. Build coverage should include configurations with and without `BOOST_MATH_EXEC_COMPATIBLE`.
