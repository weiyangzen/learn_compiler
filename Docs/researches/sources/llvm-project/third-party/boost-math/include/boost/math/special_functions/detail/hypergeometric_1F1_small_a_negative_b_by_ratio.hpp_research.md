# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_small_a_negative_b_by_ratio.hpp

## Purpose
This header handles `1F1` cases with small `a`, negative `b`, and negative `z` by using a function ratio to seed Miller-style recurrence up to a positive denominator parameter.

## Important APIs/Data Structures
`max_b_for_1F1_small_a_negative_b_by_ratio(z)` returns an empirical cutoff for the method, using a static two-column table and a precision adjustment. `hypergeometric_1F1_small_a_negative_b_by_ratio(a,b,z,pol,log_scaling)` performs the actual ratio/recurrence normalization.

## Control Flow
The cutoff helper returns `(2*z)/3` for very negative `z`; otherwise it uses `lower_bound` over the table and adjusts for precision beyond double. The evaluator computes iterations as `floor(-b)`, obtains `M(a,b,z)/M(a,b+1,z)` using forward recurrence ratio calculation, seeds arbitrary adjacent values, recurs forward until `b` is just positive, computes a reference `hypergeometric_1F1_imp` value there, and returns the normalized ratio while updating `log_scaling`.

## Dependencies
It includes `<algorithm>` and `boost/math/tools/recurrence.hpp`. It relies on recurrence coefficients from `hypergeometric_1F1_recurrence.hpp`, `hypergeometric_1F1_imp` declarations, policy iteration checks, `itrunc`, and Boost.Math tools.

## Integration Points
This is a targeted branch for the main `1F1` dispatcher when negative-`b` direct evaluation is unsafe but ratio recurrence is expected to be stable.

## Risks
The domain cutoff is empirical and table-driven. The code asserts `b + iterations != a`; if a release caller violates the assumption, recurrence coefficients may degenerate. Ratio calculation with forward recurrence is sensitive to stability, especially near table boundaries or for high-precision types where the double-derived table is only adjusted heuristically.

## Test/Build Signals
Tests should exercise every region of the cutoff table, the `z < -998` formula, and precision-dependent cutoff adjustment. Accuracy should be checked around `b` just below negative integers, `a` near zero, and normalization points just after `b` crosses positive.
