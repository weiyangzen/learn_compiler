# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/t_distribution_inv.hpp

## Purpose
Implements fast initial and refined inverse Student's t quantile helpers used by Boost.Math distributions and incomplete beta inversion. The file combines Hill's Algorithm 396, Shaw series expansions, exact low-degree cases, and a final incomplete-beta correction path.

## Important APIs/Data Structures
- `inverse_students_t_hill` implements Hill's approximation, with a normal approximation for enormous degrees of freedom.
- `inverse_students_t_tail_series` and `inverse_students_t_body_series` implement Shaw's tail and body expansions.
- `inverse_students_t` dispatches among exact integer-degree cases, large-`df` normal approximation, Shaw series, and Hill approximation.
- `find_ibeta_inv_from_t_dist` converts a Student's t inverse into beta `x`/`y` values for `b == 0.5`.
- `fast_students_t_quantile_imp` has tag-dispatched precise and fallback paths, and `fast_students_t_quantile` performs evaluation-type selection and checked narrowing.

## Control Flow
- `inverse_students_t` folds upper-tail probabilities into the lower half by symmetry, tracks whether the sign must be inverted, and handles small integer degrees of freedom first.
- Exact or semi-exact cases exist for `df == 1`, `df == 2`, `df == 4`, and an iterative polynomial case for `df == 6`; disabled cases for higher even degrees remain under `#if 0`.
- Non-integer or larger cases use a normal approximation for very large `df`, Shaw body/tail selection for `df < 3`, and Hill except in extreme tails for larger `df`.
- `fast_students_t_quantile_imp` for binary floating types refines the estimate by mapping to incomplete beta, computing the beta derivative, and applying a Halley-style correction.
- The fallback path computes the quantile directly through `ibeta_inv`, then derives `t = sqrt(df * y / x)` with overflow checks.

## Dependencies
- Includes Boost.Math config, type traits, numeric limits, `cbrt`, `round`, and `trunc`.
- Calls `erfc_inv`, `tgamma_delta_ratio`, `ibeta_inv`, `ibeta_imp`, trigonometric functions, `frexp`, `ldexp`, `itrunc`, and policy error handling.
- Uses type traits to choose the fast path only for specialized binary floating types with at most 53 mantissa bits.

## Integration Points
- `ibeta_inverse.hpp` includes this header and uses `find_ibeta_inv_from_t_dist` for beta inversions equivalent to Student's t distributions.
- Public Student's t distribution quantile implementations can call `fast_students_t_quantile`.
- NVRTC-specific forward declaration logic breaks an include cycle between this header and `ibeta_inverse.hpp`.

## Risks
- Tail handling is highly sensitive to underflow and overflow; some branches deliberately return approximations when beta-space `x` underflows.
- The sign convention is subtle because lower-tail folding, exact-case formulas, and final inversion all manipulate signs.
- The fast path is limited to binary floating types up to double precision; wider or custom types take the slower incomplete-beta path.
- Disabled exact formulas show known accuracy concerns for higher even degrees, so re-enabling them would require renewed validation.

## Test/Build Signals
- Tests should cover `df` values 1, 2, 4, 6, non-integer below 2, moderate degrees, huge degrees, central probabilities, and extreme tails.
- Integration tests should compare `fast_students_t_quantile` against the public Student's t quantile and verify symmetry around `p == 0.5`.
- Build coverage should include NVRTC/GPU-cycle guards, binary double fast path, and non-fast fallback types.
