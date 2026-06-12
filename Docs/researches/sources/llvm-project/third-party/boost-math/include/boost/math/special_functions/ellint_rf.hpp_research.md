# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_rf.hpp

## Purpose

This header implements Carlson's symmetric elliptic integral of the first kind `R_F(x, y, z)`, exposed as `boost::math::ellint_rf`. It is the central backend for Legendre first-kind elliptic integrals and a shared primitive for other Carlson functions.

The implementation handles domain constraints and important special cases before using Carlson duplication followed by a seventh-order Taylor expansion.

## Important APIs and Data Structures

Public APIs:

- `ellint_rf(T1 x, T2 y, T3 z)` evaluates `RF` with the default policy.
- `ellint_rf(T1 x, T2 y, T3 z, Policy const&)` evaluates with explicit policy control.

Internal API:

- `detail::ellint_rf_imp(x, y, z, pol)` performs validation, special-case handling, iteration, and expansion.

Important local data:

- `xn`, `yn`, `zn` are the iterated duplication arguments.
- `An` is the evolving arithmetic mean; `A0` stores the starting mean.
- `Q` and `fn` control convergence and scaling.
- `X`, `Y`, `Z`, `E2`, and `E3` are Taylor-expansion terms.

## Control Flow

The public wrapper promotes arguments, casts them to the policy evaluation type, calls `detail::ellint_rf_imp`, and narrows the result with policy checks.

`ellint_rf_imp` requires all arguments nonnegative and at most one argument equal to zero. It raises domain errors for negative values or invalid zero pairs.

The function handles special cases from DLMF identities: all equal arguments, two equal arguments, and one argument zero. Equal pairs often reduce to `RC`; a single zero uses an arithmetic-geometric iteration returning `pi / (sqrt-like mean sum)`.

The generic duplication loop repeatedly computes square roots, `lambda = sqrt(x)sqrt(y) + sqrt(x)sqrt(z) + sqrt(y)sqrt(z)`, updates the arguments and mean by quartering with `lambda`, and stops when `Q < abs(An)`. After policy iteration checking, it forms scaled deviations `X`, `Y`, and `Z`, evaluates `E2` and `E3`, and returns the Taylor expansion divided by `sqrt(An)`.

## Dependencies

This header includes and depends on:

- `ellint_rc.hpp` for two-equal-argument and related special cases.
- `constants.hpp` for `pi`.
- `policies/error_handling.hpp` for domain and iteration handling.
- `tools/numeric_limits.hpp`, `tools/config.hpp`, and `math_fwd.hpp` for generic numeric support.
- Standard math functions `sqrt`, `fabs`, and `pow`.

## Integration Points

`ellint_rf_imp` is called by `ellint_1.hpp`, `ellint_2.hpp`, `ellint_rg.hpp`, `ellint_rj.hpp`, and `ellint_3.hpp`. It is one of the most important integration points in the elliptic integral cluster.

The public API mirrors other Carlson headers, so users can call it directly or indirectly through Legendre elliptic integrals. Policy iteration limits affect the duplication loop.

## Risks

The domain rule "at most one argument can be zero" is enforced by pairwise zero-sum checks. Edits must preserve this before any square-root or division logic.

The single-zero special case uses a convergence condition based on `root_epsilon` and argument magnitudes. The generic duplication loop relies on `Q` and `fn` scaling; off-by-one changes or incorrect absolute values can break convergence or accuracy. Because many other headers call `RF`, regressions here have broad impact.

## Test and Build Signals

Compile coverage should instantiate direct `ellint_rf` calls and indirect users such as `ellint_1`. Numerical tests should include all-equal arguments, two-equal reductions to `RC`, one-zero arguments, invalid zero pairs, negative arguments, close arguments, widely separated arguments, and policy iteration-limit behavior.
