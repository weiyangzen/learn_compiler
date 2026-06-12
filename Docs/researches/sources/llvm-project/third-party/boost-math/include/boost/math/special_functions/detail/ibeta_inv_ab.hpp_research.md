# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/ibeta_inv_ab.hpp

## Purpose
Provides Boost.Math implementations for inverting the incomplete beta ratios with respect to the shape parameters `a` or `b`, rather than the usual variate `x`. The header is included after `beta.hpp` has supplied the beta-function definitions, and it exposes `ibeta_inva`, `ibetac_inva`, `ibeta_invb`, and `ibetac_invb` overload families.

## Important APIs/Data Structures
- `detail::beta_inv_ab_t<T, Policy>` is the root-finder functor; it evaluates either `ibeta(...) - p` or `p - ibetac(...)` while optionally swapping `a` and `b`.
- `detail::inverse_negative_binomial_cornish_fisher` computes a negative-binomial Cornish-Fisher starting estimate.
- `detail::ibeta_inv_ab_imp` performs endpoint handling, starting-guess selection, bracketing, and TOMS 748 solving.
- Public templates `ibeta_inva`, `ibetac_inva`, `ibeta_invb`, and `ibetac_invb` promote argument types, normalize policies, and narrow the internal result.

## Control Flow
- Public wrappers validate only the probability endpoints they own, mapping zero/one to overflow or minimum values depending on whether the requested inverse tends to infinity or zero.
- `ibeta_inv_ab_imp` chooses the smaller of `p` and `q` as the target, records whether the complement is being inverted, and builds `beta_inv_ab_t`.
- The starting point is estimated from the negative-binomial interpretation of the beta parameter inverse; very small targets and small guesses fall back to conservative multiples or fractions of the known parameter.
- `bracket_and_solve_root` expands from the guess with a dynamic factor, then uses an `eps_tolerance` based on policy digits.
- Failure to bracket or converge within `get_max_root_iterations` is reported through the policy evaluation-error path.

## Dependencies
- Uses Boost root tooling from `toms748_solve.hpp`, precision helpers, tuple/pair utilities, and policy error handling.
- Calls `boost::math::ibeta`, `boost::math::ibetac`, `boost::math::erfc_inv`, `boost::math::beta` indirectly through the included beta stack.
- Relies on Boost.Math promotion, evaluation-policy, overflow, and narrowing behavior supplied by surrounding headers.

## Integration Points
- Complements `ibeta_inverse.hpp`, which inverts the variate `x`; this file handles inverse beta distribution parameter solving.
- The `swap_ab` flag lets the same implementation serve inverse-`a` and inverse-`b` APIs without duplicating the root logic.
- Policy normalization disables float/double promotion and asserts undefined discrete quantile behavior, matching Boost.Math special-function conventions.

## Risks
- Accuracy depends heavily on the negative-binomial initial guess; poor guesses increase bracketing work or can trip max-iteration policy limits.
- Endpoint behavior intentionally maps some probabilities to overflow and others to minimum finite values; callers must not treat all endpoints symmetrically.
- Parameter swapping and complement inversion are easy to break because the functor's argument order and target sign both depend on booleans.

## Test/Build Signals
- Useful tests cover `p`/`q` endpoints, inverse-`a` and inverse-`b` symmetry, small and large fixed parameters, and cases where `p < q` versus `q < p`.
- Build coverage should include policy variants for overflow/evaluation errors and non-default precision types.
- Convergence tests should exercise the branch where the negative-binomial approximation is rejected and the branch where TOMS 748 must expand the bracket.
