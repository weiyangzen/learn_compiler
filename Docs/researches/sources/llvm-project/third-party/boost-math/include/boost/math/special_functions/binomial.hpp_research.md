# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/binomial.hpp

## Purpose
This header provides `boost::math::binomial_coefficient`, computing `n choose k` for non-integral result types with policy-aware error handling.

## Important APIs/Data Structures
- Public APIs: `binomial_coefficient<T>(unsigned n, unsigned k, const Policy&)` and `binomial_coefficient<T>(unsigned n, unsigned k)`.
- A specialization handles `float` with the default policy by promoting through double.
- Uses `max_factorial<T>` and `unchecked_factorial<T>` for table-backed exact products where possible.

## Control Flow
The function rejects integral result types at compile time and raises a domain error when `k > n`. Trivial cases return `1` or `n`. When `n` fits the factorial table for `T`, it computes the factorial ratio directly. Otherwise it uses the beta-function identity, choosing the smaller side of `k` versus `n-k`, checks for zero as overflow, inverts, and rounds to the nearest integer with `ceil(result - 0.5f)`.

## Dependencies
Direct dependencies are Boost config/type traits, `math_fwd.hpp`, factorials, `beta.hpp`, and policy error handling.

## Integration Points
This is a public combinatorial helper and also participates in beta-related internals. The large-`n` path depends directly on `boost::math::beta`, so beta function accuracy and policy behavior influence binomial coefficients beyond the factorial table.

## Risks
Integral result types are intentionally disallowed even for small exact answers. Large-`n` accuracy depends on the beta identity and final rounding; near overflow or precision limits, a value can round incorrectly. The `float` default-policy specialization changes evaluation precision compared with an explicit non-default policy.

## Test/Build Signals
Tests should cover `k > n`, edge cases `k == 0`, `k == n`, `k == 1`, table and beta paths, symmetry in `k`, float specialization behavior, overflow policy behavior, and comparison with exact integer values where representable.
