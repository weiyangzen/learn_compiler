# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_jn.hpp

## Purpose
This header implements integer-order cylindrical Bessel `J_n(x)` for arbitrary signed integer `n` and real `x`. It selects between direct order-zero/order-one kernels, forward recurrence, small-argument series, backward recurrence, and large-argument asymptotics.

## Important APIs/Data Structures
The primary API is `boost::math::detail::bessel_jn(int n, T x, const Policy& pol)`. It uses recurrence variables `prev`, `current`, `next`, a sign `factor`, and a `scale` guard to avoid recurrence overflow. It imports `CF1_jy`, `bessel_j_small_z_series`, and `asymptotic_bessel_j_large_x_2`.

## Control Flow
The function first applies reflection identities for negative order and negative argument. If the asymptotic large-`x` limit is met, it directly uses the large-argument approximation. Orders `0` and `1` dispatch to `bessel_j0` and `bessel_j1`; `x == 0` returns zero for higher orders. When `n < abs(x)`, forward recurrence is used from `J_0` and `J_1`. Otherwise, small `x` or `n > x*x/4` uses the small-`z` series; the remaining case uses a continued fraction and backward recurrence normalized by `J_0(x)`.

## Dependencies
It includes Boost config, assertions, policy error handling, gamma support, order-zero/order-one kernels, fractional J/Y helpers, asymptotic helpers, and series helpers.

## Integration Points
This is the integer-order fast path for public `cyl_bessel_j`. It supplies seeds and behavior that other headers, including zero-finding helpers, expect through top-level Boost.Math Bessel functions.

## Risks
Forward recurrence is only stable when `n < abs(x)`, so branch predicates are central to accuracy. Backward recurrence needs scaling to avoid overflow and can fail if continued-fraction convergence changes. Reflection identities must be applied before special cases.

## Test/Build Signals
Tests should cover negative `n`, negative `x`, `n == 0/1`, `x == 0`, forward versus backward recurrence boundaries, and small-argument series. Policy iteration checks provide build/runtime signals for unexpectedly large recurrence counts.
