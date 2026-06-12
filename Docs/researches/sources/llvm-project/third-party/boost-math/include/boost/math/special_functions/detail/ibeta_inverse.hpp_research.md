# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/ibeta_inverse.hpp

## Purpose
Implements inverse incomplete beta functions over the variate `x`, including complement handling and optional return of `y = 1 - x`. It combines special cases, Temme asymptotic inversions, Student's t shortcuts, power approximations, and Halley/Newton refinement.

## Important APIs/Data Structures
- `detail::temme_root_finder<T>` solves the implicit Temme eta-to-`x` equations.
- `temme_method_1_ibeta_inverse`, `temme_method_2_ibeta_inverse`, and `temme_method_3_ibeta_inverse` provide large-parameter asymptotic starting estimates.
- `detail::ibeta_roots<T, Policy>` returns function value plus first and second derivatives for iterative refinement.
- `detail::ibeta_inv_imp` is the main internal dispatcher.
- Public `ibeta_inv` and `ibetac_inv` overloads perform type promotion, domain checks, policy normalization, and checked narrowing.

## Control Flow
- `ibeta_inv_imp` first resolves exact endpoints, `a == b == 0.5`, `a == 1`, `b == 1`, and the Student's t case `b == 0.5`.
- For `a + b > 5`, it prefers Temme methods: method 1 for near-symmetric large parameters, method 2 for moderate ratios, and method 3 for highly unequal parameters requiring inverse gamma estimates.
- For smaller parameters, it selects branches based on whether both parameters are below one, both above one, or mixed; each branch computes an initial `x`, `y`, and search bounds around an inflection-aware region.
- If the guess lands above `0.5`, the implementation swaps parameters and complements the target to iterate on the smaller side.
- The final solve uses Halley iteration on host builds and Newton-Raphson under `BOOST_MATH_HAS_GPU_SUPPORT`, then returns either `x` or `1 - x` depending on the accumulated inversion flag.

## Dependencies
- Includes Boost.Math config, precision, roots, tuple, beta, erf, fpclassify, and `detail/t_distribution_inv.hpp`.
- Calls incomplete beta internals through `ibeta_imp`, public `ibeta`, `beta`, inverse gamma APIs, `erfc_inv`, and elementary functions such as `log1p`, `expm1`, `sin`, `asin`, and `pow`.
- Uses Boost policies for digits, error reporting, promotion control, discrete-quantile policy, and checked narrowing.

## Integration Points
- Public distribution quantiles that depend on incomplete beta inversion ultimately flow through this header.
- `t_distribution_inv.hpp` calls back into `ibeta_inv` for high-precision Student's t quantiles, while this file also uses the t-distribution approximation as a beta special case.
- GPU builds use Newton-only refinement and include an NVRTC forward-declaration accommodation in the companion t-distribution header.

## Risks
- The algorithm has many region-specific approximations; small edits to thresholds can affect convergence and numerical stability across wide parameter ranges.
- The `invert` flag is mutated by several swaps, so `py` and the returned value can become inconsistent if a branch forgets to swap bounds or complements.
- Very small roots deliberately avoid denormalized lower bounds in some cases, trading exact tiny answers for practical convergence.
- Exception-disabled and GPU builds take different paths around fallback handling and derivative-based iteration.

## Test/Build Signals
- Tests should cover endpoints, `a`/`b` domain errors, `py` complement output, symmetric `a == b`, both-small, both-large, mixed-parameter, and extremely skewed parameter regimes.
- Regression cases should include Boost issue-style boundary clamps near `x == 0`/`1`, Temme method 2 root failures, and `x` guesses outside computed bounds.
- Build signals include host versus GPU iteration selection, exception-enabled versus `BOOST_MATH_NO_EXCEPTIONS`, and policy max-root-iteration failures.
