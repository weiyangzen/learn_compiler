# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_3.hpp

## Purpose

This header implements Boost.Math Legendre elliptic integrals of the third kind. It exposes complete `ellint_3(k, v)` and incomplete `ellint_3(k, v, phi)` overloads, with policy support.

The implementation handles many special cases before reducing the general problem to Carlson `RF` and `RJ`. The extra parameter is represented internally as `v`, with `vc = 1-v` passed alongside it to avoid avoidable cancellation.

## Important APIs and Data Structures

Public APIs:

- `ellint_3(T1 k, T2 v)` computes the complete third-kind integral Pi(v, k).
- `ellint_3(T1 k, T2 v, T3 phi)` computes the incomplete third-kind integral Pi(v, phi, k), unless the third argument is a policy.
- `ellint_3(T1 k, T2 v, T3 phi, Policy const&)` is the explicit incomplete policy overload.

Internal APIs:

- `detail::ellint_pi_imp(v, k, vc, pol)` computes the complete integral.
- `detail::ellint_pi_imp(v, phi, k, vc, pol)` computes the incomplete integral.
- Dispatch helpers distinguish a policy-valued third argument from an actual `phi`.

Important data:

- `vc` is carried as `1-v` and used in formulas where directly recomputing `1-v` could lose significance.
- Carlson variables `x`, `y`, `z`, and `p` are built from `cos(phi)^2`, `1-k^2 sin(phi)^2`, `1`, and `1-v sin(phi)^2` or an equivalent cancellation-safe expression.

## Control Flow

The incomplete implementation first computes `sin(abs(phi))` and checks whether `k^2 sin^2(phi) > 1`, which would make the result invalid for the real-valued API. It then handles reductions: `v == 0` becomes first-kind F, positive `v` with `1/v < sin^2(phi)` is a complex-result domain error, `v == 1` has a formula involving F and E, and exact `phi == pi/2` delegates to the complete integral.

When `phi` is outside `[0, pi/2]`, the code normalizes by periodicity using `fmod_workaround` and rounded quadrant counts. Very large `phi` returns only the complete-period contribution. Negative `phi` is handled by sign inversion.

The code has special branches for `k == 0`, negative `v`, and `k == 1`. Negative `v` is transformed to a positive parameter using Abramowitz and Stegun identities, combining recursive Pi calls, first-kind F, and an atan correction. The general case asserts normalized nonnegative `phi`, builds Carlson arguments, and returns `sin(phi) * (RF(x, y, z) + v sin^2(phi) RJ(x, y, z, p) / 3)`.

The complete implementation checks `|k| < 1` and `v < 1`, handles `v == 0` through complete first kind, transforms negative `v`, and otherwise evaluates `RF(0, 1-k^2, 1) + v RJ(0, 1-k^2, 1, 1-v) / 3`.

## Dependencies

This header includes and depends on:

- `ellint_rf.hpp` and `ellint_rj.hpp` for the main Carlson backend.
- `ellint_1.hpp` and `ellint_2.hpp` for special cases and transformations.
- `log1p.hpp` and `atanh.hpp` for stable logarithmic/hyperbolic formulas.
- `constants.hpp`, `round.hpp`, and `tools/workaround.hpp` for periodic normalization.
- `policies/error_handling.hpp` for domain errors and narrowing.

## Integration Points

This is the Legendre third-kind public wrapper over the Carlson layer. It integrates with the first- and second-kind headers by delegating special cases to `ellint_f_imp`, `ellint_e_imp`, and public `ellint_1`.

The header uses `BOOST_MATH_CUDA_ENABLED` rather than only `BOOST_MATH_GPU_ENABLED` on its main functions, indicating intended CUDA compatibility for supported dependency sets.

## Risks

Third-kind integrals have complex-valued regions in the mathematical function. This header intentionally reports those as policy-controlled domain errors for the real API, so boundary logic around `v`, `phi`, and `k` is critical.

The negative-`v` transformation and `v == 1`/`k == 1` formulas combine several large terms and can be cancellation-sensitive. The exact `phi == half_pi` branch is necessarily approximate because `pi/2` is not exactly representable for binary floating types. Periodic normalization for large `phi` has the same fragility as the first- and second-kind headers.

## Test and Build Signals

Build coverage should instantiate complete and incomplete overloads with mixed argument types and explicit policies. Numerical tests should cover `v = 0`, `v < 0`, `v` near 1, `k = 0`, `k` near 1, `phi` near `0` and `pi/2`, negative `phi`, large `phi`, and domain-error paths that would otherwise produce complex values.
