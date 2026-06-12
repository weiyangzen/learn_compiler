# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_jy_asym.hpp

## Purpose
This partial header provides large-argument asymptotic expansions for `J_v(x)`, `Y_v(x)`, and `I_v(x)`, plus a Temme-style small-`x` asymptotic helper for Y. It is not intended to be included independently.

## Important APIs/Data Structures
Key APIs are `asymptotic_bessel_amplitude`, `asymptotic_bessel_phase_mx`, `asymptotic_bessel_y_large_x_2`, `asymptotic_bessel_j_large_x_2`, `asymptotic_bessel_large_x_limit`, `temme_asymptotic_y_small_x`, and `asymptotic_bessel_i_large_x`. The functions are templated on `T` and, where needed, `Policy`.

## Control Flow
Amplitude and phase helpers compute truncated A&S expansion terms using `mu = 4*v*v`. The J and Y large-`x` functions combine amplitude and phase with `sin(x)`, `cos(x)`, `sin_pi`, and `cos_pi` addition formulas to avoid directly subtracting large multiples of pi. The limit predicates decide when the asymptotic path is accurate enough relative to type epsilon. The I large-`x` path forms a short expansion and splits `exp(x)` into `exp(x/2)` factors.

## Dependencies
The header includes Boost configuration, constants, factorials, and floating-point classification. It also relies on gamma, policy, and trigonometric helpers being available in the including translation unit.

## Integration Points
`bessel_jy.hpp`, `bessel_jn.hpp`, `bessel_yn.hpp`, and `bessel_ik.hpp` use these helpers to bypass slower recurrences or continued fractions when `x` is large compared to order.

## Risks
Asymptotic expansions are only valid in the selected region. Over-broad predicates can silently reduce accuracy, while too-narrow predicates can hurt performance or convergence. Large `x` still depends on standard library argument reduction for `sin`/`cos`.

## Test/Build Signals
Tests should compare behavior just below and above `asymptotic_bessel_large_x_limit`, include high order and high `x`, and verify overflow behavior in `asymptotic_bessel_i_large_x`. Build signals include GPU annotations and partial-header inclusion ordering.
