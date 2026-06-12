# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/t_test.hpp

## Purpose
This header implements one-sample, two-sample, Welch, and paired-sample Student t-tests returning test statistics and two-sided p-values.

## Important APIs/Data Structures
- Public APIs: `one_sample_t_test`, `two_sample_t_test`, and `paired_samples_t_test`.
- Overloads accept precomputed summary values, iterator ranges, or containers where applicable.
- Return type is `std::pair<statistic, pvalue>`, with integral inputs promoted to `double`.

## Control Flow
One-sample tests compute `(sample_mean - assumed_mean) / sqrt(sample_variance / n)` and evaluate a Student-t distribution with `n - 1` degrees of freedom. Two-sample iterator tests compute mean and sample variance for both samples, compare standard deviations, and choose Welch when one standard deviation is more than twice the other; otherwise they use pooled variance. Paired tests build a delta vector, validate equal lengths, compute delta mean/variance, and test against zero.

## Dependencies
It includes standard math, iterator, utility, type-trait, vector, stdexcept headers, `boost/math/distributions/students_t.hpp`, and `boost/math/statistics/univariate_statistics.hpp`.

## Integration Points
It is a statistical testing layer over univariate summary functions and Boost.Math distributions. It follows the library's no-promotion policy pattern for distribution evaluation.

## Risks
No explicit sample-size validation is done before variance and degrees-of-freedom calculations in several overloads, so small or empty ranges can fail downstream. Zero sample variance can divide by zero. The automatic Welch-versus-pooled rule is heuristic, not caller-controlled. The paired test allocates a full delta vector rather than streaming differences.

## Test/Build Signals
Tests should cover precomputed and range/container overloads, integral promotion, equal and unequal variances, unequal paired lengths, one-sample edge sizes, zero variance, and p-values against known statistical references.
