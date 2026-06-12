# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/detail/hypergeometric_pdf.hpp

## Purpose
This detail header evaluates the hypergeometric probability mass function accurately across small and large population sizes. It selects between factorial table lookup, prime factorization, and Lanczos or log-gamma evaluation depending on parameter size and available precision machinery.

## Important APIs/Data Structures
The public helper is `hypergeometric_pdf<T, Policy>(x, r, n, N, pol)`. Internal implementations include `hypergeometric_pdf_factorial_imp`, `hypergeometric_pdf_prime_imp`, `hypergeometric_pdf_lanczos_imp`, and a fallback Lanczos overload for `undefined_lanczos` that uses `lgamma`.

Supporting utilities include `bubble_down_one`, `sort_functor`, `integer_power`, `hypergeometric_pdf_prime_loop_data`, and `hypergeometric_pdf_prime_loop_result_entry`. The prime loop uses a linked list of partial products to manage overflow and underflow.

## Control Flow
The wrapper promotes the result and evaluation types and normalizes policy. If `N` fits the factorial table, it computes the exact factorial ratio using alternating numerator and denominator multiplication/division. If `N` fits the prime lookup table, it factors the factorial ratio into prime powers and multiplies partial products carefully. Otherwise it evaluates a Lanczos-based ratio of factorials, or falls back to exponentiated log-gamma terms when Lanczos is undefined.

After computation the wrapper clamps results above one to one and below zero to zero before checked narrowing.

## Dependencies
The header depends on Boost.Math constants, Lanczos, gamma, fixed powers, prime tables, policy error handling, standard algorithms, integer types, and optional instrumentation.

## Integration Points
This helper is used by hypergeometric CDF and quantile implementations. It is also the source of recurrence starting values for those algorithms. Policy normalization controls evaluation precision and narrowing behavior.

## Risks
The file contains multiple numerically sensitive algorithms with different overflow/underflow characteristics. Prime factor recursion and Lanczos exponent balancing are complex, so mechanical refactoring can change numerical behavior. The top-level function assumes parameters are already in valid hypergeometric support; validation is expected in the caller.

## Test/Build Signals
Tests should compare all three evaluation paths against exact rational or high-precision references, including path boundaries at `max_factorial` and largest prime-table values. Stress tests should cover extreme tails, zero probabilities, and narrowing behavior. Build signals include Lanczos availability and instrumentation-free compilation.
