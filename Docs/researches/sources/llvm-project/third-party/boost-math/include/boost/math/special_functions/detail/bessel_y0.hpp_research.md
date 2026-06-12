# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_y0.hpp

## Purpose
This header implements the internal order-zero Bessel function of the second kind, also called Neumann function `Y_0(x)`. It uses rational approximations with logarithmic corrections for `x <= 8` and a Hankel asymptotic expansion for large `x`.

## Important APIs/Data Structures
The main API is `boost::math::detail::bessel_y0(T x, const Policy&)`. Coefficient arrays `P1/Q1`, `P2/Q2`, `P3/Q3`, `PC/QC`, and `PS/QS` cover finite intervals and large-argument corrections. Root constants `x1`, `x2`, `x3` and split constants improve behavior near zeros.

## Control Flow
The function asserts `x > 0`. For `x <= 3`, `(3, 5.5]`, and `(5.5, 8]`, it evaluates a rational approximation and adds `2*log(x/root)*J_0(x)/pi`, using `bessel_j0`. For `x > 8`, it evaluates Hankel correction rational functions and combines them with `sin(x)` and `cos(x)` addition formulas for the `x - pi/4` phase.

## Dependencies
The header depends on Boost config, `bessel_j0.hpp`, constants, rational tools, big constants, policy error handling, assertions, and standard math functions.

## Integration Points
`bessel_yn.hpp` uses `bessel_y0` as the order-zero direct path and as a seed for forward recurrence. Fractional-order `Y_v` code uses separate but conceptually related machinery in `bessel_jy.hpp`.

## Risks
The real-valued function is undefined for `x <= 0`, so callers must enforce policy errors before or at this level. Accuracy near zeros depends on split root constants and the coupled `J_0` logarithmic correction. Large-argument accuracy depends on trigonometric argument reduction.

## Test/Build Signals
Tests should cover `x` near zero, all branch boundaries `3`, `5.5`, and `8`, root neighborhoods, and large `x`. MSVC warning pragmas and float128 warning suppression are build signals.
