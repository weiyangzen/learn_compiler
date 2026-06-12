# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_derivatives_linear.hpp

## Purpose
This detail header implements first-derivative formulas for Bessel families using linear recurrence identities. It is consumed by `bessel_prime.hpp` after special-case, series, and asymptotic branches have been considered.

## Important APIs/Data Structures
- `bessel_j_derivative_linear`
- `sph_bessel_j_derivative_linear`
- `bessel_i_derivative_linear`
- `bessel_k_derivative_linear`
- `bessel_y_derivative_linear`
- `sph_neumann_derivative_linear`
- Dispatch overloads specialize behavior for integer and maybe-integer Bessel tags.

## Control Flow
The generic J derivative returns `(J_{v-1}(x) - J_{v+1}(x)) / 2`, while integer J has a specialized expression using `J_v` and `J_{v+1}`. Spherical J uses `j_{v-1} - (v+1)j_v/x`. I uses `(I_{v-1} + I_{v+1}) / 2` and returns immediately if the result is infinite. K uses `-K_{v-1} - v*K_v/x`, with integer and maybe-integer overloads choosing the correct tag. Y/Neumann derivatives mirror the J-style recurrence, and spherical Neumann uses `y_{v-1} - (v+1)y_v/x`.

## Dependencies
The file includes `<iostream>` but otherwise relies on Bessel implementation functions and tag types already visible through includers such as `bessel_prime.hpp` and `bessel.hpp`.

## Integration Points
`bessel_prime.hpp` delegates default derivative cases here. These helpers call lower-level Bessel implementation functions rather than public wrappers, preserving the current policy, tag dispatch, and evaluation type.

## Risks
The formulas divide by `x`; callers must validate nonzero or positive domains before reaching this file. Recurrence formulas can suffer cancellation when neighboring Bessel values are close. The maybe-integer K path uses `floor(v) == v`, so numeric type semantics affect dispatch. Because this is a detail header, it assumes required names are already declared by the including context.

## Test/Build Signals
Tests should reach these paths through public prime APIs and compare against recurrence identities and finite differences. Important cases include integer and non-integer orders, small but nonzero `x`, K maybe-integer dispatch, infinite I derivative handling, and spherical recurrence consistency.
