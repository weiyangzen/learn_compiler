# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_j1.hpp

## Purpose
This header implements the internal order-one cylindrical Bessel function of the first kind, `J_1(x)`. It mirrors the structure of `bessel_j0.hpp`, with rational approximations around low-order zeros and a large-argument Hankel expansion.

## Important APIs/Data Structures
The main API is `boost::math::detail::bessel_j1(T x)`. Static coefficient arrays cover rational approximations for two finite intervals and sine/cosine correction functions for large `x`. The code tracks a `sign`/`value` style flow because `J_1` is odd and callers may pass negative arguments.

## Control Flow
The function handles `x == 0` by returning zero. It works with `w = abs(x)` for branch selection. For `w <= 4` and `4 < w <= 8`, it evaluates root-bracketed rational approximations. For `w > 8`, it applies a Hankel expansion using `sin(x)` and `cos(x)` addition formulas for the `x - 3*pi/4` phase. The final result is negated for negative original `x`.

## Dependencies
The header depends on Boost configuration, constants, rational evaluation, big constants, assertions, and standard math functions.

## Integration Points
`bessel_jn.hpp` uses `bessel_j1` as the order-one seed for forward recurrence and direct `n == 1` evaluation. `bessel_y1.hpp` also depends on it for logarithmic correction terms in `Y_1`.

## Risks
Root-bracketing constants and signs are accuracy-critical. Large-argument accuracy is dependent on standard library trigonometric reduction. Because this detail function accepts negative `x`, it differs from `bessel_j0` and must keep odd-function sign handling intact.

## Test/Build Signals
Tests should cover `x == 0`, positive and negative arguments, branch boundaries `4` and `8`, first root neighborhoods, and high-magnitude values. Build checks should include compilers using `BOOST_MATH_USE_FLOAT128`.
