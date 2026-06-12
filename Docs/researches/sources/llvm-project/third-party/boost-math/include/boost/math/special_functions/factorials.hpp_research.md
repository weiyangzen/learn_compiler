# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/factorials.hpp

## Purpose

This header implements factorial-related Boost.Math functions for non-integral result types: `factorial`, `double_factorial`, `falling_factorial`, and `rising_factorial`. It combines table lookup for small factorials with gamma-function based formulas for larger or generalized cases.

The header is policy-aware and excludes rising/falling factorial support from GPU builds when `tgamma_delta_ratio` support is not available.

## Important APIs and Data Structures

Public APIs:

- `factorial<T>(unsigned i)` and `factorial<T>(unsigned i, Policy const&)`.
- `double_factorial<T>(unsigned i)` and `double_factorial<T>(unsigned i, Policy const&)`.
- `falling_factorial(RT x, unsigned n)` and policy overloads, when GPU support is not enabled.
- `rising_factorial(RT x, int n)` and policy overloads, when GPU support is not enabled.

Internal APIs:

- `detail::rising_factorial_imp(x, n, pol)`.
- `detail::falling_factorial_imp(x, n, pol)`.

Important data and traits:

- `max_factorial<T>::value` and `unchecked_factorial<T>(i)` provide precomputed factorial table access.
- Static assertions reject integral result types for factorial and double-factorial templates.
- `tgamma`, `tgamma_delta_ratio`, `floor`, `ceil`, `ldexp`, and `sign` are used for larger/general products.

## Control Flow

`factorial<T>` first checks that `T` is not integral. If `i <= max_factorial<T>::value`, it returns `unchecked_factorial<T>(i)`. Otherwise it computes `tgamma(i+1, pol)`, returns overflowed values directly if `tgamma` already signaled overflow, and rounds with `floor(result + 0.5)`.

`double_factorial<T>` splits odd and even inputs. Odd values below the table limit are computed from `i! / (2^n n!)` and rounded. Large odd values use a gamma formula involving `tgamma(i/2 + 1) / sqrt(pi)` and powers of two with overflow checks. Even values compute `(i/2)! * 2^(i/2)` with overflow checks. If no safe path remains, it raises overflow.

`rising_factorial_imp` handles negative `x` by translating to a falling factorial with a possible sign change and reciprocal for negative `n`. It handles `n == 0`, `x == 0`, and cases where `x+n` crosses below zero before using `1 / tgamma_delta_ratio(x, n)`.

`falling_factorial_imp` handles zero and negative `x`, then covers small `x`, products crossing a nonpositive gamma argument, and the simple positive gamma-ratio case using `tgamma_delta_ratio(x+1, -n)`.

## Dependencies

This header includes and depends on:

- `gamma.hpp` for `tgamma` and `tgamma_delta_ratio`.
- `special_functions/detail/unchecked_factorial.hpp` for factorial tables and `max_factorial`.
- `policies/error_handling.hpp` for overflow signaling.
- `tools/type_traits.hpp` and `tools/precision.hpp`.
- Standard math operations imported through `BOOST_MATH_STD_USING`.

## Integration Points

These functions are public Boost.Math special functions. They integrate with the policy system for overflow and with gamma-function implementations for values outside table ranges.

`rising_factorial` and `falling_factorial` call each other for sign transformations, so their behavior is coupled. They are omitted under `BOOST_MATH_HAS_GPU_SUPPORT` because the needed gamma-ratio helper is not currently supported there.

## Risks

The templates intentionally reject integral `T` because factorials overflow integer types quickly. Callers expecting integer factorials must convert explicitly.

Overflow checks rely on `ldexp` scaling and comparisons against `tools::max_value<T>()`; off-by-one errors in exponents would produce silent overflow or false positives. Rising and falling factorials have many sign and pole-crossing branches, especially for negative `x` and negative `n`, so regression tests need to cover those transitions.

## Test and Build Signals

Build coverage should instantiate floating result types and verify that integral result types fail at compile time. Numerical tests should cover table-boundary factorials, values just beyond the table, odd and even double factorials, overflow paths, rising/falling factorials with positive and negative `x`, negative `n` for rising factorial, zero cases, and builds with and without `BOOST_MATH_HAS_GPU_SUPPORT`.
