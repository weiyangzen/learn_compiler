# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/log1p.hpp

## Purpose

This header provides Boost.Math implementations of `log1p(x)` and `log1pmx(x) = log(1+x)-x`, with policy-aware error handling, type promotion, GPU annotations, and fallbacks for types or environments where the standard library implementation is unavailable or insufficient.

## Important APIs/Data Structures

- `detail::log1p_series<T>` is a non-copyable Taylor-series functor producing terms for `log(1+x)`.
- `detail::log1p_imp` is overloaded by precision tag: generic series path for unknown/high precision, rational approximations for 24-, 53-, and 64-bit precision.
- `log1p(T x, const Policy&)` promotes the argument, selects evaluation and precision policy types, dispatches to `log1p_imp`, and checked-narrows back to the public result type.
- Overloads for `float`, `double`, and `long double` use `std::log1p` or NVRTC-compatible global C functions after policy domain checks.
- `log1p(T x)` supplies default policy.
- `log1pmx(T x, const Policy&)` computes `log(1+x)-x` accurately near zero by dropping the first Taylor term.
- C++ fixed-width float overloads are conditionally provided for `std::float32_t`, `std::float64_t`, and `std::float128_t`.

## Control Flow

Every public entry checks the mathematical domain `x >= -1`; `x < -1` raises a domain error and `x == -1` raises an overflow-style negative infinity through policy machinery. Generic `log1p_imp` uses plain `log(1+x)` for `|x| > 0.5`, returns `x` when `|x| < epsilon`, and otherwise sums `log1p_series` until policy epsilon or max-iteration limits.

Precision-specialized paths follow the same domain and magnitude checks, then evaluate precomputed rational approximations and multiply by `x`. `log1pmx` uses direct `log(1+x)-x` outside a wider region, returns `-x*x/2` for tiny inputs, and otherwise starts the same series after consuming the first term.

## Dependencies

The header uses Boost.Math configuration, promotion, precision, numeric limits, rational/polynomial evaluation, series summation, policy error handling, `math_fwd.hpp`, assertions, and `fpclassify`. It conditionally includes `<stdfloat>` for C++23 fixed-width floats and relies on standard `<cmath>` functions through Boost's `BOOST_MATH_STD_USING` convention.

## Integration Points

`log1p` is forward-declared and policy-wrapped in `math_fwd.hpp`, and is used by nearby functions such as `powm1.hpp` and by any Boost.Math code needing cancellation-safe logarithms near zero. `log1pmx` provides a related internal/public primitive for formulas where subtracting `x` from `log(1+x)` would lose precision.

## Risks

The generic Taylor-series path can be slow close to the edge of its convergence region and depends on policy iteration limits. The rational approximation tables are precision-specific constants, so accidental edits can create subtle accuracy regressions. Overloads using `std::log1p` delegate behavior to the platform C library after Boost policy checks. The `std::float128_t` path may route through `long double` only when the precisions match; otherwise it returns to the generic series implementation.

## Test/Build Signals

Tests should cover domain errors at values below `-1`, the `x == -1` overflow path, tiny positive/negative values, transition thresholds around `0.5` and `0.95`, policy iteration behavior, and type promotion. Build coverage should include standard CPU builds, NVRTC-guarded builds, C++ modes with and without `<stdfloat>`, and platforms with or without long double math functions.
