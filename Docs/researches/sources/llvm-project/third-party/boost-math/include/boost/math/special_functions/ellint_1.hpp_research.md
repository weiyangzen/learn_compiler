# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_1.hpp

## Purpose

This header implements Boost.Math Legendre elliptic integrals of the first kind. It exposes `boost::math::ellint_1(k)` for the complete integral K(k) and `boost::math::ellint_1(k, phi)` for the incomplete integral F(phi, k), with policy-aware overloads.

The implementation bridges Legendre form to Carlson symmetric form. Incomplete F(phi, k) is normalized into a range suitable for Carlson evaluation and then computed through `ellint_rf_imp`; complete K(k) is computed as `RF(0, 1-k^2, 1)`, except for optimized coefficient paths for common floating precisions.

## Important APIs and Data Structures

Public APIs:

- `ellint_1(T k)` computes the complete first-kind integral.
- `ellint_1(T k, Policy const&)` is selected through the internal policy-dispatch helper when the second argument is a policy.
- `ellint_1(T1 k, T2 phi)` computes the incomplete first-kind integral, unless `phi` is detected as a policy.
- `ellint_1(T1 k, T2 phi, Policy const&)` is the explicit policy overload.

Internal APIs:

- `detail::ellint_f_imp(phi, k, pol, one_minus_k2)` computes incomplete F using the provided `1-k^2` value to avoid recomputing or losing precision.
- `detail::ellint_k_imp(k, pol, one_minus_k2)` computes complete K by calling `ellint_rf_imp`.
- Precision-tagged `detail::ellint_k_imp(..., integral_constant<int, 0/1/2>)` chooses between table/rational-like polynomial approximations for double/long-double precision and the generic Carlson implementation.

Important type machinery:

- `tools::promote_args` determines public return types from mixed arguments.
- `policies::evaluation` selects the internal evaluation type.
- `policies::checked_narrowing_cast` converts the evaluation result back to the public result type.
- Precision tags are selected from `numeric_limits<T>::digits`.

## Control Flow

For incomplete `ellint_1(k, phi, pol)`, the public wrapper promotes arguments, casts to the evaluation type, and calls `detail::ellint_f_imp(phi, k, pol)`.

`ellint_f_imp` first handles sign by evaluating with `abs(phi)` and negating the result at the end. Infinite or maximum-size `phi` raises overflow. Very large finite `phi` bypasses range reduction and returns the duplication-period contribution `2 * phi * K(k) / pi`.

For normal finite `phi`, the function reduces `phi` modulo `pi/2`, rounds the quadrant count, and reflects odd quadrants so that the Carlson formula sees an argument within the principal interval. It checks `k^2 * sin^2(phi) < 1`, builds Carlson arguments using `cot^2(phi)` and `1/sin^2(phi)`, then evaluates `RF(cot^2(phi), 1/sin^2(phi)-k^2, 1/sin^2(phi))`. Complete-period contributions are added as `m * K(k)`.

For complete `ellint_1(k)`, the policy-dispatch overload selects a precision tag. The generic path checks `|k| <= 1`, raises overflow at `|k| == 1`, and returns `ellint_rf_imp(0, 1-k^2, 1, pol)`. The specialized double and long-double paths use piecewise polynomial coefficient tables in `m = k^2`, falling back to the generic Carlson path near high-risk ranges.

## Dependencies

This header includes and depends on:

- `ellint_rf.hpp` for Carlson `RF`, the core numerical backend.
- `constants.hpp` for `pi` and `half_pi`.
- `policies/error_handling.hpp` for domain, overflow, and narrowing behavior.
- `tools/type_traits.hpp`, `tools/workaround.hpp`, and `round.hpp` for overload dispatch and robust argument reduction.
- Standard math operations imported by `BOOST_MATH_STD_USING`, including `sin`, `cos`, `sqrt`, `fabs`, `abs`, and `log`.

## Integration Points

`ellint_1.hpp` is consumed by `ellint_3.hpp` for third-kind special cases and transformations that need complete or incomplete first-kind values. It also forms part of the public Boost.Math special-functions surface declared through `math_fwd.hpp`.

The header participates in Boost.Math's policy model: callers can control promotion, error signaling, and narrowing through `Policy`. GPU-related macros (`BOOST_MATH_GPU_ENABLED`) keep the functions available in GPU-compatible builds where dependencies permit.

## Risks

Range reduction of very large `phi` is numerically fragile; the implementation explicitly switches behavior once `phi > 1/epsilon`, but this gives only the period contribution and assumes the reduced phase is unusable. Boundary cases around `k^2 * sin^2(phi) == 1` raise domain errors, so callers near singularities can see abrupt behavior.

The optimized complete-integral coefficient tables are precision-specific and split by `m` intervals. Any edit to thresholds, coefficients, or precision-tag selection can cause subtle accuracy regressions. The `one_minus_k2` path is important near `|k| == 1`; recomputing it carelessly can worsen cancellation.

## Test and Build Signals

This is a header-only implementation. A useful build signal is successful compilation of callers that instantiate complete and incomplete overloads with `float`, `double`, `long double`, and mixed argument types. Numerical tests should cover `k = 0`, `|k|` near 1, negative `phi`, quadrant boundaries around multiples of `pi/2`, very large `phi`, and policy-controlled domain/overflow behavior.
