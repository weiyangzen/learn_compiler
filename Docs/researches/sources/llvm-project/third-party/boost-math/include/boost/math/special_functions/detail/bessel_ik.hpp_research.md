# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_ik.hpp

## Purpose
This header implements shared fractional-order machinery for modified Bessel functions `I_v(x)` and `K_v(x)`. It computes one or both functions simultaneously so it can use stable recurrences, Wronskian relationships, Temme series, and continued fractions without duplicating work.

## Important APIs/Data Structures
Key APIs are `bessel_ik(T v, T x, T* result_I, T* result_K, int kind, const Policy& pol)`, `bessel_i_small_z_series`, `temme_ik`, `CF1_ik`, and `CF2_ik`. The `need_i` and `need_k` flags control which results are required. `cyl_bessel_i_small_z` is a summation functor for `tools::sum_series`.

## Control Flow
Negative order is reflected to positive order, and the fractional part `u = v - round(v)` is normalized into roughly `[-1/2, 1/2]`. For `K`, the code uses Temme's method when `x <= 2` and `CF2_ik` otherwise, then forward-recurs from `u` to `v`. If `I` is needed, it chooses an asymptotic large-`x` path, a small-`z` series path, or `CF1_ik` plus the Wronskian relation. Reflection for negative order uses `sin_pi` and `K_v`, with explicit scaling and overflow checks.

## Dependencies
The file depends on Boost configuration, integer types, numeric limits, type traits, series summation, sign utilities, rounding, gamma functions, `sin_pi`, constants, and policy error handling.

## Integration Points
Higher-level `cyl_bessel_i` and `cyl_bessel_k` implementations use this for nontrivial real order. It also calls `asymptotic_bessel_i_large_x` from the J/Y asymptotic helper header through transitive inclusion expectations in the Bessel implementation layer.

## Risks
This code is numerically delicate. Risks include non-convergence of continued fractions, recurrence overflow, loss of scale tracking, and incorrect behavior if callers pass invalid `x <= 0` despite the internal assertion. Reflection for negative orders can overflow when the `K` contribution dominates.

## Test/Build Signals
Tests should exercise `x <= 2`, `x > 2`, small `x/v`, huge `x`, negative non-integer orders, and cases near recurrence overflow such as large order with moderate `x`. Policy paths should verify `check_series_iterations` and overflow handling.
