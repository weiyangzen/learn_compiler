# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/jacobi_zeta.hpp

## Purpose
This header implements the Jacobi zeta function using Carlson elliptic integral `RJ` and complete elliptic integral `K`.

## Important APIs/Data Structures
- `detail::jacobi_zeta_imp(T phi, T k, const Policy&, T kp)` computes with a supplied complementary parameter `kp = 1 - k*k`.
- `detail::jacobi_zeta_imp(T phi, T k, const Policy&)` computes `kp` internally.
- Public APIs: `jacobi_zeta(k, phi, policy)` and default-policy overload.

## Control Flow
The implementation records the sign of `phi`, evaluates with nonnegative `phi`, and restores odd symmetry at the end. It computes `sin(phi)`, `cos(phi)`, `one_minus_ks2`, and `k^2`. For `k == 1`, it uses the simplified expression `sin(phi) * sign(cos(phi))`. Otherwise it evaluates `k^2 * sin(phi) * cos(phi) * sqrt(one_minus_ks2) * RJ(...) / (3 * K(k))`.

## Dependencies
The file depends on Boost config, promotion tools, math forward declarations, `ellint_1.hpp`, `ellint_rj.hpp`, `sign.hpp`, constants, policy error handling, and workaround utilities.

## Integration Points
`heuman_lambda.hpp` calls `jacobi_zeta_imp` directly in its large-`phi` branch. The public wrapper follows Boost.Math promotion and checked narrowing.

## Risks
There is no explicit modulus-domain validation in this header; invalid `k` behavior is inherited from elliptic integral calls. The `k == 1` special case has discontinuity considerations at zeros of `cos(phi)`. Accuracy depends on Carlson integral and complete elliptic integral implementations.

## Test/Build Signals
Tests should cover odd symmetry in `phi`, `phi = 0`, `k = 0`, `k = 1`, values near `cos(phi) = 0`, invalid modulus propagation, and consistency with Heuman lambda integration points.
