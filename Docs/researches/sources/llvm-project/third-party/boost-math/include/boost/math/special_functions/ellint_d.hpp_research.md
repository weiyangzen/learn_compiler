# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_d.hpp

## Purpose

This header implements Boost.Math's Legendre elliptic integral D in complete and incomplete forms. It exposes `boost::math::ellint_d(k)` and `boost::math::ellint_d(k, phi)` with policy-aware overloads.

D is closely related to the second-kind integral and Carlson `RD`. The complete form is `RD(0, 1-k^2, 1) / 3`, while the incomplete form reduces `phi` by periodicity and calls `RD` with transformed trigonometric arguments.

## Important APIs and Data Structures

Public APIs:

- `ellint_d(T k)` computes the complete D(k).
- `ellint_d(T k, Policy const&)` is selected through internal policy dispatch.
- `ellint_d(T1 k, T2 phi)` computes incomplete D(k, phi), unless the second argument is a policy.
- `ellint_d(T1 k, T2 phi, Policy const&)` is the explicit policy overload.

Internal APIs:

- `detail::ellint_d_imp(k, pol)` computes complete D.
- `detail::ellint_d_imp(phi, k, pol)` computes incomplete D.
- `detail::ellint_d(k, pol, true_type)` and `detail::ellint_d(k, phi, false_type)` implement policy-vs-phi dispatch.

Important type machinery:

- `tools::promote_args` for public result type.
- `policies::evaluation` for internal calculation type.
- `policies::checked_narrowing_cast` for safe return conversion.

## Control Flow

The incomplete public overload casts `k` and `phi` to the evaluation type, then calls `detail::ellint_d_imp(phi, k, pol)`.

`ellint_d_imp(phi, k, pol)` handles negative `phi` by sign inversion. Infinite or maximum-size `phi` raises overflow. Very large finite `phi` returns `2 * phi * D(k) / pi`, matching the periodic contribution.

For ordinary values, it reduces `phi` modulo `pi/2`, rounds the quadrant count, and reflects odd quadrants. It then computes `sin(phi)`, `cos(phi)`, `c = 1/sin^2(phi)`, `cm1 = cot^2(phi)`, and `k^2`. If `k^2 sin^2(phi) > 1`, it raises a domain error. A reduced zero angle returns zero; otherwise the result is `sign * RD(cm1, c-k^2, c) / 3`, plus `m * D(k)` for complete periods.

The complete path requires `|k| < 1` in practice, returning a domain error when `abs(k) >= 1`. Very small `k` returns `pi/4`; otherwise it computes `RD(0, 1-k^2, 1) / 3`.

## Dependencies

This header includes and depends on:

- `ellint_rd.hpp` for the primary Carlson backend.
- `ellint_rf.hpp` and `ellint_rg.hpp`, included as part of the elliptic group even though `RD` is the central call in this file.
- `constants.hpp`, `round.hpp`, and `tools/workaround.hpp` for periodic normalization.
- `tools/type_traits.hpp` and `policies/error_handling.hpp` for generic Boost.Math API behavior.

## Integration Points

`ellint_d.hpp` is an auxiliary elliptic special-function header that sits beside `ellint_1.hpp` and `ellint_2.hpp`. It shares the same public-overload style, policy integration, and Carlson backend as the other Legendre elliptic wrappers.

It directly integrates with `ellint_rd_imp`, so changes to `RD` domain handling, convergence, or accuracy propagate into D.

## Risks

The complete implementation rejects `abs(k) >= 1`, even though the diagnostic text says `|k| <= 1`; this boundary behavior matters for callers expecting inclusive wording. Incomplete D has singular behavior near `k^2 sin^2(phi) == 1`.

The range-reduction and period-addition logic mirrors other elliptic wrappers and is sensitive to large `phi` and quadrant boundaries. The computation of `c = 1/sin^2(phi)` can overflow for very tiny nonzero angles, although the zero-angle branch catches exactly reduced zero.

## Test and Build Signals

Useful compilation tests instantiate `ellint_d` complete and incomplete forms with default and custom policies. Numerical tests should cover `k = 0`, small `k`, `|k|` near 1, negative `phi`, `phi = 0`, quadrant boundaries, very large `phi`, and the domain branch where `k^2 sin^2(phi) > 1`.
