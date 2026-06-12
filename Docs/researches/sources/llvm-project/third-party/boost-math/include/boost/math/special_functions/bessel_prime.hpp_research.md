# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/bessel_prime.hpp

## Purpose
This header exposes first derivatives of cylindrical and spherical Bessel/Neumann functions. It combines special-case handling, asymptotic and series shortcuts, and linear recurrence formulas.

## Important APIs/Data Structures
- Public APIs: `cyl_bessel_j_prime`, `sph_bessel_prime`, `cyl_bessel_i_prime`, `cyl_bessel_k_prime`, `cyl_neumann_prime`, and `sph_neumann_prime`.
- Detail APIs mirror the public functions with `_imp` suffixes.
- Uses Bessel dispatch tags from `bessel_traits` and linear derivative helpers from `detail/bessel_derivatives_linear.hpp`.

## Control Flow
J-prime rejects negative non-integer `x`, handles `x == 0`, uses large-`x` asymptotics when allowed, uses a small-`z` derivative series for small arguments or large order, special-cases order zero as `-J_1`, and otherwise falls back to the linear derivative relation. Spherical J-prime validates `x`, special-cases order zero and zero argument, then uses the spherical linear relation.

I-prime handles negative non-integer `x`, zero cases, order zero as `I_1`, and linear recurrence otherwise. K-prime and Neumann-prime require positive `x`, special-case order zero, and use K/Y linear relations; Neumann-prime additionally has large-argument asymptotic and non-integer small-`z` series branches. Spherical Neumann-prime delegates to the spherical linear relation after validation.

## Dependencies
Direct dependencies are `math_fwd.hpp`, `bessel.hpp`, `detail/bessel_jy_derivatives_asym.hpp`, `detail/bessel_jy_derivatives_series.hpp`, and `detail/bessel_derivatives_linear.hpp`.

## Integration Points
The public APIs reuse result type and tag selection from `bessel.hpp`. Airy zero-finding and Bessel zero detail helpers can use value/derivative pairs, so derivative correctness affects Newton-based algorithms outside this file.

## Risks
Branch thresholds for asymptotic versus series versus linear recurrence are numerically sensitive. Domain behavior for `x == 0` and negative arguments differs by family and order. The linear formulas evaluate neighboring Bessel functions and may amplify cancellation or overflow. Function names in checked-narrowing diagnostics must remain consistent for policy error reporting.

## Test/Build Signals
Useful tests compare derivatives against finite differences and recurrence identities across J/I/K/Y and spherical variants. Boundary cases include `x == 0`, negative integer and non-integer inputs, order zero, large `x`, small `x`, and policy-driven domain/overflow handling.
