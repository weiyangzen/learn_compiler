# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_rd.hpp

## Purpose

This header implements Carlson's elliptic integral `R_D(x, y, z)`, exposed as `boost::math::ellint_rd`. Mathematically, `RD(x, y, z)` is the `RJ(x, y, z, z)` specialization and is used by second-kind and D elliptic integral wrappers.

The implementation combines domain checks, special-case formulas, a zero-argument arithmetic-geometric path, and Carlson duplication with a Taylor expansion.

## Important APIs and Data Structures

Public APIs:

- `ellint_rd(T1 x, T2 y, T3 z)` evaluates `RD` with the default policy.
- `ellint_rd(T1 x, T2 y, T3 z, Policy const&)` evaluates with explicit policy control.

Internal API:

- `detail::ellint_rd_imp(x, y, z, pol)` performs the numerical work.

Important local data:

- `xn`, `yn`, `zn` are the iterated duplication variables.
- `An` and `A0` track the evolving and initial weighted means.
- `Q`, `fn`, and `RD_sum` control convergence and accumulated correction terms.
- `E2` through `E5` hold Taylor expansion invariants.

## Control Flow

The public wrapper promotes and casts arguments, then calls `detail::ellint_rd_imp`.

`ellint_rd_imp` requires `x >= 0`, `y >= 0`, `z > 0`, and not both `x` and `y` zero. It raises policy-controlled domain errors otherwise.

Special cases handle equal arguments and zero arguments. When `y == z` or `x == y`, the function may express the result through `RC` if the argument ratio is large enough to avoid cancellation; otherwise it falls through to the generic duplication method. If one of `x` or `y` is zero, it swaps to make `x == 0` and uses a special arithmetic-geometric computation from Carlson's formulas.

The generic path initializes a weighted mean `(x + y + 3z) / 5`, iterates Carlson duplication with square roots and `lambda`, accumulates `RD_sum`, and stops when `Q < An` or policy iteration limits are reached. It then computes Taylor terms `E2` through `E5`, combines them with `fn * An^(-3/2)`, and adds `3 * RD_sum`.

## Dependencies

This header includes and depends on:

- `ellint_rc.hpp` for equal-argument special cases.
- `policies/error_handling.hpp` for domain and iteration checks.
- `tools/promotion.hpp`, `tools/config.hpp`, and `math_fwd.hpp` for public API mechanics.
- Standard math functions `sqrt`, `fabs`, and `pow`.

## Integration Points

`RD` is used by `ellint_2.hpp`, `ellint_d.hpp`, `ellint_rg.hpp`, and `ellint_rj.hpp`. It is both a public Carlson API and a shared backend for Legendre elliptic functions.

Policy iteration limits from Boost.Math are respected through `get_max_series_iterations` and `check_series_iterations`, so callers can influence failure behavior for nonconvergence.

## Risks

The cancellation-avoidance branches depend on ratio thresholds such as `1.3`. Changing them can trade cancellation in the `RC` formula against slower or different generic convergence.

The `x == 0` special path includes algebra intended to avoid cancellation when `y` is close to `z`; edits to that rearrangement are high risk. The duplication loop must update `Q`, `fn`, and `RD_sum` consistently or the Taylor correction will be wrong.

## Test and Build Signals

Build tests should instantiate public overloads with mixed arithmetic types and policies. Numerical tests should cover domain errors, `x == y == z`, one zero argument, equal-pair cases, close-argument cases that fall through to duplication, and convergence under restricted policy iteration counts.
