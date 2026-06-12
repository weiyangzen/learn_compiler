# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/heuman_lambda.hpp

## Purpose
This header implements Heuman's lambda function using elliptic integrals and the Jacobi zeta function.

## Important APIs/Data Structures
- `detail::heuman_lambda_imp(T phi, T k, const Policy&)` performs the computation.
- `heuman_lambda(T1 k, T2 phi, const Policy&)` and default-policy overload expose the public API.
- Precision tag selection chooses an `ellint_k_imp` overload for the large-`phi` path.

## Control Flow
The implementation validates `abs(k) <= 1`. It computes `sin(phi)`, `cos(phi)`, `k^2`, complementary parameter `kp = 1 - k^2`, and `delta`. For `abs(phi) <= pi/2`, it evaluates a Carlson integral expression using `ellint_rf_imp` and `ellint_rj`. For larger `phi`, it computes a ratio of incomplete to complete elliptic integrals with complementary modulus and adds a Jacobi-zeta correction scaled by `K(k) / (pi/2)`. A special domain error is raised when `1 - k^2 == 1` on the large-`phi` branch.

## Dependencies
The header depends on Boost config, numeric limits, type traits, math forward declarations, `ellint_rj.hpp`, `ellint_1.hpp`, `jacobi_zeta.hpp`, constants, policy error handling, and workaround utilities.

## Integration Points
It reuses elliptic integral internals rather than duplicating Carlson iteration. Its public wrapper follows Boost.Math promotion and checked-narrowing conventions, making it usable alongside other elliptic APIs.

## Risks
Branch behavior differs for `abs(phi) <= pi/2` and larger phases, so continuity near the boundary matters. The large-`phi` path depends on `jacobi_zeta_imp` with precomputed `k2` and several elliptic integral calls. Invalid modulus handling is policy-controlled.

## Test/Build Signals
Tests should cover `k = 0`, `abs(k) = 1`, `phi` around `pi/2`, negative `phi`, large `phi`, and policy domain errors. Cross-checks against independent elliptic-function references are useful because the implementation composes several primitives.
