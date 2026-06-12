# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_rc.hpp

## Purpose

This header implements Carlson's degenerate elliptic integral `R_C(x, y)`, exposed as `boost::math::ellint_rc`. `RC` is a building block for the other Carlson symmetric integrals and for special cases inside the Legendre elliptic wrappers.

The implementation uses direct closed-form formulas rather than an iterative duplication loop. It includes support for negative `y` by returning the Cauchy principal value.

## Important APIs and Data Structures

Public APIs:

- `ellint_rc(T1 x, T2 y)` evaluates `RC(x, y)` with the default policy.
- `ellint_rc(T1 x, T2 y, Policy const&)` evaluates with explicit policy control.

Internal API:

- `detail::ellint_rc_imp(x, y, pol)` performs validation and computation.

Important type machinery:

- `tools::promote_args<T1, T2>` determines the public result type.
- `policies::evaluation<result_type, Policy>` chooses the internal calculation type.
- `policies::checked_narrowing_cast` returns the result safely.

## Control Flow

The public wrapper promotes arguments, casts to the evaluation type, and calls `detail::ellint_rc_imp`.

`ellint_rc_imp` raises a domain error for `x < 0` and for `y == 0`. If `y < 0`, it transforms the arguments to a positive-`y` form and records a multiplicative prefix `sqrt(x / (x-y))`, representing the Cauchy principal value transformation.

The core evaluation then branches into closed forms:

- `x == 0`: `pi/2 / sqrt(y)`.
- `x == y`: `1 / sqrt(x)`.
- `y > x`: `atan(sqrt((y-x)/x)) / sqrt(y-x)`.
- `y < x` and `y/x > 0.5`: a `log1p`-based formula to avoid cancellation.
- Otherwise: a logarithmic formula using square roots.

The final result is multiplied by the negative-`y` prefix when applicable.

## Dependencies

This header includes and depends on:

- `log1p.hpp` for stable logarithms when `x` and `y` are close.
- `constants.hpp` for `half_pi`.
- `policies/error_handling.hpp` for domain handling and return conversion.
- `math_fwd.hpp` and `tools/config.hpp` for Boost.Math declarations and configuration.
- Standard math functions `sqrt`, `atan`, and `log`.

## Integration Points

`ellint_rc_imp` is called by `ellint_rf.hpp`, `ellint_rd.hpp`, `ellint_rg.hpp`, and `ellint_rj.hpp` for equal-argument and cancellation-avoidance special cases. It is the lowest-level Carlson routine in this file group.

Because other Carlson functions delegate to `RC` for special cases, changes here can affect all elliptic integral wrappers.

## Risks

The negative-`y` Cauchy principal value branch is mathematically distinct from ordinary real-valued integration. Callers and tests must treat that as intentional behavior.

Several formulas divide by `sqrt(x)`, `sqrt(y-x)`, or `sqrt(x-y)`. The branch ordering is therefore important for avoiding division by zero. The `y/x > 0.5` threshold chooses between cancellation-safe and direct logarithmic formulas; moving it can change accuracy.

## Test and Build Signals

Compile tests should instantiate mixed-type and policy overloads. Numerical coverage should include `x == 0`, `x == y`, `y > x`, `0 < y < x` with close and far ratios, `y < 0`, `x < 0` domain errors, and `y == 0` domain errors. Since other elliptic integrals depend on `RC`, downstream elliptic tests also serve as integration signals.
