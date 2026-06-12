# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_2.hpp

## Purpose

This header implements Boost.Math Legendre elliptic integrals of the second kind. It provides `boost::math::ellint_2(k)` for the complete integral E(k) and `boost::math::ellint_2(k, phi)` for the incomplete integral E(phi, k), with policy-enabled overloads.

The implementation expresses the generic complete integral through Carlson `RG`, while the incomplete integral is reduced to a principal interval and computed with Carlson `RF` and `RD`. It also contains precision-specific polynomial approximations for complete E(k) at common binary precisions.

## Important APIs and Data Structures

Public APIs:

- `ellint_2(T k)` computes complete E(k).
- `ellint_2(T1 k, T2 phi)` computes incomplete E(phi, k), unless the second argument is a policy.
- `ellint_2(T k, Policy const&)` and `ellint_2(T1 k, T2 phi, Policy const&)` provide explicit policy-aware evaluation.

Internal APIs:

- `detail::ellint_e_imp(phi, k, pol)` computes incomplete E.
- `detail::ellint_e_imp(k, pol, integral_constant<int, 2>)` is the generic complete E path using Carlson `RG`.
- `detail::ellint_e_imp(k, pol, integral_constant<int, 0/1>)` are coefficient-table paths for common precisions.

Important type machinery:

- `tools::promote_args` and `policies::evaluation` determine public and evaluation types.
- Precision tags are selected from `numeric_limits<T>::digits`.
- `policies::checked_narrowing_cast` guards conversion from the evaluation type to the result type.

## Control Flow

The incomplete public overload promotes/casts inputs and calls `detail::ellint_e_imp(phi, k, pol)`.

`ellint_e_imp(phi, k, pol)` returns zero immediately when `phi == 0`, handles negative `phi` by sign inversion, raises overflow for maximum-size `phi`, and for extremely large finite `phi` returns the period contribution `2 * phi * E(k) / pi`.

It has dedicated shortcuts for `k == 0`, where E(phi, 0) is `phi`, and `|k| == 1`, where the ellipse degenerates and the result is expressed through rounded multiples of `pi` plus a sine remainder. For the general case it reduces `phi` modulo `pi/2`, reflects odd quadrants, checks `k^2 * sin^2(phi) < 1`, and evaluates a Carlson expression involving `RF`, `RD`, and a square-root correction. Full-period contributions are added using complete E(k).

For complete E(k), the generic path checks `|k| <= 1`, returns `1` at `|k| == 1`, and computes `2 * ellint_rg_imp(0, 1-k^2, 1, pol)`. The precision-specialized paths use piecewise polynomial coefficients in `m = k^2` and fall back to the generic path for high-`m` or unsupported ranges.

## Dependencies

This header includes and depends on:

- `ellint_rf.hpp`, `ellint_rd.hpp`, and `ellint_rg.hpp` for Carlson symmetric integrals.
- `constants.hpp` for `pi` and `half_pi`.
- `policies/error_handling.hpp` for error signaling and conversion checks.
- `tools/numeric_limits.hpp`, `tools/type_traits.hpp`, `tools/workaround.hpp`, and `round.hpp` for precision selection and range reduction.
- Standard math functions such as `sin`, `cos`, `sqrt`, `fabs`, and `abs`.

## Integration Points

`ellint_2.hpp` is used by `ellint_3.hpp` for special-case formulas when the third-kind integral reduces to first- and second-kind terms. It also depends on Carlson headers that are shared by the rest of the elliptic-integral group.

The API follows Boost.Math policy conventions, so it integrates with callers that configure promotion and error handling. The complete integral precision tags align with the same pattern used by `ellint_1.hpp`.

## Risks

The incomplete formula has several cancellation-sensitive expressions, especially around small `phi`, `k` near 1, and `k^2 * sin^2(phi)` near 1. The code includes a small-angle shortcut, but changes to that threshold can alter accuracy.

Range reduction for very large `phi` is approximate by design. The precision-specific coefficient tables are a maintenance risk because they encode interval assumptions and are easy to perturb accidentally.

## Test and Build Signals

Header-only build coverage should instantiate complete and incomplete overloads across common floating types and policy configurations. Numerical tests should cover `k = 0`, `|k| = 1`, `|k| > 1` domain errors, negative `phi`, quadrant boundaries, small `phi`, and large `phi`. Cross-checks against Carlson `RG/RF/RD` identities are especially useful for detecting regressions.
