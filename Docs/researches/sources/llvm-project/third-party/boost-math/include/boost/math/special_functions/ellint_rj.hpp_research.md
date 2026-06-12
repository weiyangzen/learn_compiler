# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_rj.hpp

## Purpose

This header implements Carlson's elliptic integral of the third kind `R_J(x, y, z, p)`, exposed as `boost::math::ellint_rj`. It is the Carlson backend for Legendre third-kind integrals and also generalizes `RD`.

The implementation supports positive `p` with Carlson duplication and handles negative `p` by computing a Cauchy principal value transformation.

## Important APIs and Data Structures

Public APIs:

- `ellint_rj(T1 x, T2 y, T3 z, T4 p)` evaluates `RJ` with the default policy.
- `ellint_rj(T1 x, T2 y, T3 z, T4 p, Policy const&)` evaluates with explicit policy control.

Internal APIs:

- `detail::ellint_rj_imp(x, y, z, p, pol)` validates arguments and handles `p < 0`.
- `detail::ellint_rj_imp_final(x, y, z, p, pol)` handles positive-`p` special cases and the generic duplication algorithm.
- `detail::ellint_rc1p_imp(y, pol)` computes `RC(1, 1+y)` with stable formulas for several `y` ranges.

Important local data:

- `xn`, `yn`, `zn`, `pn` are the duplication variables.
- `An`, `A0`, `delta`, `Q`, and `fmn` control convergence and scaling.
- `RC_sum` accumulates the `RC` correction terms required by the `RJ` duplication formula.
- `E2` through `E5` are Taylor-expansion invariants.

## Control Flow

The public wrapper promotes and casts inputs, then calls `detail::ellint_rj_imp`.

`ellint_rj_imp` requires `x`, `y`, and `z` to be nonnegative, `p != 0`, and at most one of `x`, `y`, and `z` to be zero. If `p < 0`, it sorts `x`, `y`, and `z`, transforms `p` to a positive value, combines `RJ`, `RF`, and `RC` terms, divides by `z + q`, and returns the Cauchy principal value.

For `p > 0`, `ellint_rj_imp_final` first handles equal-argument identities and `z == p`, reducing to `RD` or `RC` where possible. Otherwise it iterates Carlson duplication. Each iteration computes square roots, a denominator `Dn`, a correction `En`, and adds either `RC(1, 1+En)` or a cancellation-safe direct `RC` call to `RC_sum`. It updates the mean and scale until the convergence test passes.

The final result is a Taylor expansion using `X`, `Y`, `Z`, `P`, and `E2` through `E5`, plus `6 * RC_sum`.

## Dependencies

This header includes and depends on:

- `ellint_rc.hpp` for correction terms and special cases.
- `ellint_rf.hpp` for negative-`p` transformations.
- `ellint_rd.hpp` for the `p == z` and equal-argument reductions.
- `policies/error_handling.hpp` and `tools/numeric_limits.hpp`.
- Standard math functions `sqrt`, `atan`, `log`, and `fabs`.

## Integration Points

`ellint_3.hpp` calls `ellint_rj_imp` in the general incomplete and complete third-kind formulas. `ellint_rd.hpp` is mathematically a specialization of `RJ`, and this header also calls `RD` for those special cases.

The implementation is policy-aware for domain and iteration behavior and follows the same direct-public plus `detail::*_imp` pattern as the other Carlson headers.

## Risks

The negative-`p` path is complex and depends on sorted `x`, `y`, and `z`; incorrect ordering changes the transformed parameter and can break the principal-value calculation. The `En` near `-1` branch exists specifically to avoid cancellation when computing `1+En`; removing it would risk severe accuracy loss.

The function string used for domain errors omits one format argument in the literal, which may affect diagnostics. Equal-argument reductions use ratio thresholds to avoid cancellation, and those thresholds are numerically significant.

## Test and Build Signals

Tests should instantiate direct `ellint_rj` calls and third-kind Legendre users. Numerical coverage should include positive `p`, negative `p`, `p == z` reductions to `RD`, equal-argument cases, one-zero cases, invalid zero pairs, `p == 0` domain errors, and cases that exercise the `En` near `-1` branch.
