# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/gamma_inva.hpp

## Purpose
This header implements inversion of the incomplete gamma functions with respect to the shape parameter `a`: `gamma_p_inva(x, p)` and `gamma_q_inva(x, q)`. It is an implementation fragment included by `gamma.hpp` after the normal incomplete gamma APIs are available.

## Important APIs/Data Structures
`detail::gamma_inva_t<T, Policy>` is the root-finding functor that evaluates either `gamma_p(a, z) - p` or `p - gamma_q(a, z)` depending on which tail is numerically preferable. `detail::inverse_poisson_cornish_fisher` supplies an initial guess using the incomplete-gamma/Poisson relationship and an inverse normal approximation from `erfc_inv`. `detail::gamma_inva_imp` owns the shared inversion algorithm. Public wrappers are `gamma_p_inva(T1 x, T2 p, Policy)`, `gamma_q_inva(T1 x, T2 q, Policy)`, and policy-default overloads.

## Control Flow
The wrappers normalize policy promotion, handle endpoint probabilities, cast to evaluation type, and narrow the result back. `gamma_inva_imp` rejects impossible endpoints, builds a root functor for the smaller tail, chooses an initial guess from `z`, selects a multiplicative bracketing factor, and calls `bracket_and_solve_root` with `eps_tolerance`. If the TOMS 748 solver exhausts the policy iteration budget, it raises an evaluation error using the best bracket.

## Dependencies
It includes Boost.Math config and `boost/math/tools/toms748_solve.hpp`, while relying on symbols supplied by the including gamma header: `gamma_p`, `gamma_q`, policies, constants, tools, and `erfc_inv`.

## Integration Points
This file extends the gamma public API and must be included only after core gamma functions are declared. It participates in Boost.Math policy behavior for promotion, maximum root iterations, overflow, evaluation errors, and GPU annotation.

## Risks
Endpoint behavior is intentionally asymmetric: `p == 0` and `q == 1` raise overflow, while the opposite endpoints return `min_value`. Bad starting guesses can increase solve time, particularly for very small `z`. The Cornish-Fisher estimate depends on inverse erfc quality and can be fragile for extreme probabilities.

## Test/Build Signals
Tests should round-trip `gamma_p(gamma_p_inva(x,p), x)` and `gamma_q(gamma_q_inva(x,q), x)` across small, moderate, and large `x`. Edge tests need `p/q` near 0 and 1, policy iteration limits, promoted float/double behavior, and GPU-enabled compilation paths where applicable.
