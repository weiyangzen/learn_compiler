# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/igamma_inverse.hpp

## Purpose
Implements inverses of the normalized incomplete gamma functions `P(a, x)` and `Q(a, x)`, exposed as `gamma_p_inv` and `gamma_q_inv`. The implementation follows DiDonato and Morris approximations for initial guesses, then refines with derivative-aware root iteration.

## Important APIs/Data Structures
- `detail::find_inverse_s` approximates a normal deviate used by DiDonato-Morris equation 31.
- `detail::didonato_SN` and `detail::didonato_FN` implement helper series from equation 34.
- `detail::find_inverse_gamma` selects an initial estimate for `x` across `a == 1`, `a < 1`, and `a > 1` regimes.
- `detail::gamma_p_inverse_func<T, Policy>` returns function value, first derivative, and second derivative for root refinement.
- `detail::gamma_p_inv_imp` and `detail::gamma_q_inv_imp` implement validation, endpoint handling, guess generation, iteration, and underflow handling.

## Control Flow
- Public wrappers promote `a` and probability arguments and delegate to `gamma_p_inv_imp` or `gamma_q_inv_imp`.
- The implementation rejects non-positive `a` and probabilities outside `[0, 1]`, maps impossible upper endpoints to overflow, and returns zero for lower endpoints.
- `find_inverse_gamma` uses closed forms for `a == 1`, several DiDonato-Morris cases for `a < 1`, and normal/gamma-tail approximations for larger `a`.
- If the initial guess is already expected to have about ten digits and the target type has limited precision, the guess can be returned directly.
- Otherwise, host builds use `halley_iterate`; GPU builds use `newton_raphson_iterate`; both respect policy max-root-iteration checks.

## Dependencies
- Includes Boost.Math config, integer types, tuple, gamma, sign, roots, and policy error handling.
- Calls `gamma_incomplete_imp`, `gamma_p_derivative`, `tgamma`, `lgamma`, `log1p`, exponentials, and polynomial helpers.
- Uses policy digits, max iterations, overflow/domain/underflow/evaluation behavior, and promotion choices.

## Integration Points
- Used directly by public Boost.Math incomplete gamma inverse APIs and indirectly by `ibeta_inverse.hpp` Temme method 3.
- The root functor intentionally flips to the complement when probability is near one to reduce cancellation.
- GPU support alters the refinement method while preserving the same initial-guess machinery.

## Risks
- Initial-estimate formulas are partitioned by empirical thresholds; changing them can affect both accuracy and convergence.
- Near-zero results are clamped to `tools::min_value<T>()` before iteration and may raise underflow if the refined value stays there.
- The second derivative calculation has explicit overflow protection, including a workaround for a known clang-on-M1 issue; simplifying it risks platform-specific failures.
- `p` near one and `q` near zero expose cancellation and information-loss limits inherent in the input probability.

## Test/Build Signals
- Tests should exercise `a < 1`, `a == 1`, large `a`, extreme tails, endpoint overflow/zero handling, and complement symmetry between `P` and `Q`.
- Build coverage should include host Halley, GPU Newton, low precision, high precision, and policy max-iteration failure modes.
- Numerical validation should compare forward composition, such as `gamma_p(a, gamma_p_inv(a, p))`, across dense probability grids.
