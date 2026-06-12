# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_jy_derivatives_asym.hpp

## Purpose
This partial header provides large-argument asymptotic expansions for derivatives `J'_v(x)` and `Y'_v(x)`. It mirrors the non-derivative asymptotic helper but uses A&S derivative amplitude and phase formulas.

## Important APIs/Data Structures
The important functions are `asymptotic_bessel_derivative_amplitude`, `asymptotic_bessel_derivative_phase_mx`, `asymptotic_bessel_y_derivative_large_x_2`, `asymptotic_bessel_j_derivative_large_x_2`, and `asymptotic_bessel_derivative_large_x_limit`. There are no persistent data structures beyond local expansion variables.

## Control Flow
The amplitude helper computes a truncated expansion in powers of `1/(2x)^2`; the phase helper computes correction terms in powers of `1/(4x)`. J and Y derivative functions compute amplitude and phase, then use sine/cosine addition formulas for the shifted phase `x - pi*(v/2 - 1/4)`. The limit predicate reuses the same broad rule as the non-derivative Bessel asymptotic helper.

## Dependencies
The file itself has no explicit includes beyond its guard, so it assumes the including header provides Boost constants, tools precision helpers, `sin_pi`, `cos_pi`, `BOOST_MATH_STD_USING`, and instrumentation macros.

## Integration Points
Derivative implementations in the broader Boost.Math Bessel layer can call these functions when `x` is large relative to order. The limit predicate should stay synchronized with `bessel_jy_asym.hpp`.

## Risks
Because this is a partial header, including it alone will fail unless dependencies are already present. The phase-shift signs differ from non-derivative J/Y formulas; sign regressions are easy if formulas are refactored. The asymptotic validity predicate is approximate.

## Test/Build Signals
Tests should compare derivative identities such as `J'_v = J_{v-1} - v J_v/x` and `Y'_v = Y_{v-1} - v Y_v/x` in the large-`x` region. Build checks should ensure the expected including headers provide all unqualified helper names.
