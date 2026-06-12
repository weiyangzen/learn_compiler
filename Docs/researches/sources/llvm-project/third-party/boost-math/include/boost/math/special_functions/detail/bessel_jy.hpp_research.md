# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_jy.hpp

## Purpose
This header implements the shared fractional-order real Bessel `J_v(x)` and `Y_v(x)` engine. It computes either or both functions using Steed's method, Temme series, small-argument series, continued fractions, Hankel approximations, and reflection formulas.

## Important APIs/Data Structures
The central API is `boost::math::detail::bessel_jy(T v, T x, T* J, T* Y, int kind, const Policy& pol)`. Flags `need_j` and `need_y` select outputs. Helper APIs include `hankel_PQ`, `temme_jy`, `CF1_jy`, and `CF2_jy`. The algorithm tracks normalized order `u`, integer shift `n`, Wronskian `W`, phase factors `cp/sp`, recurrence scale `Yv_scale`, and continued-fraction ratios.

## Control Flow
Negative order is reflected to positive order, with sine/cosine factors precomputed. `x == 0` has special handling for finite `J_0`, zero `J_v`, and invalid `Y`. For small `x` and J-only cases, it uses `bessel_j_small_z_series`; for small non-integer cases it may compute both small-`z` J and Y. Large `x` can use asymptotic helpers or `hankel_PQ`. Otherwise, `x <= 2` uses Temme's Y series plus forward recurrence and a Wronskian-derived J, while `x > 2` uses CF1/CF2, backward recurrence for J normalization, and forward recurrence for Y. Final reflection and overflow-scaled Y handling are applied before return.

## Dependencies
Dependencies include Boost numeric limits, type traits, gamma, sign, hypot, `sin_pi`, `cos_pi`, rounding, J/Y asymptotic and series detail headers, constants, and policy error handling.

## Integration Points
This is the main implementation backend for non-integer public `cyl_bessel_j` and `cyl_neumann`. Integer-order wrappers share CF and series helpers from this file's ecosystem.

## Risks
The branch tree encodes numerical stability assumptions. Risks include continued-fraction non-convergence, catastrophic cancellation in reflection, recurrence overflow, accuracy loss for large trigonometric arguments, and order values beyond `int` range.

## Test/Build Signals
Test signals should include small `x`, `x <= 2`, `x > 2`, large-`x` asymptotic selection, negative non-integer orders, integer-order transitions, and J-only/Y-only `kind` flags. Policy iteration and overflow paths need explicit coverage.
