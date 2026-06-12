# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_by_ratios.hpp

## Purpose
This header evaluates `1F1` in difficult negative-`b` regions by computing ratios of adjacent functions through recurrence continued fractions, then normalizing the absolute value through a Wronskian or a reference recurrence.

## Important APIs/Data Structures
The main predicates and evaluators are `is_in_hypergeometric_1F1_from_function_ratio_negative_b_region`, `hypergeometric_1F1_from_function_ratio_negative_b`, `hypergeometric_1F1_is_in_forwards_recurence_for_negative_b_region`, `hypergeometric_1F1_from_function_ratio_negative_b_forwards`, and `hypergeometric_1F1_from_function_ratio_negative_ab`. A large static `float data[][3]` table encodes experimentally determined forward-recurrence stability boundaries.

## Control Flow
The negative-`b`, positive-`a,z` path first computes `M(a+1,b+1,z)/M(a,b,z)` using `function_ratio_from_backwards_recurrence`. It then computes companion values `M(1+a-b,2-b,z)` and `M(2+a-b,3-b,z)` and applies the Wronskian identity to solve for `M(a,b,z)`, carefully moving exponential factors into `log_scaling`. The forward path instead computes a ratio from forward recurrence and normalizes against a reference value after shifting `b` past zero. The negative-`a,b` path uses a ratio on `b`, converts it to the `a+b` ratio, and normalizes similarly.

## Dependencies
It includes `boost/math/tools/recurrence.hpp` and Boost policy error handling. It relies on recurrence coefficient types from `hypergeometric_1F1_recurrence.hpp` and on `hypergeometric_1F1_imp` forward declarations.

## Integration Points
This file is a specialized branch in the `1F1` dispatcher for regions where ordinary series and direct recurrence fail. It shares `log_scaling` and policy iteration checks with the rest of the implementation.

## Risks
The stability regions are empirical and conservative; wrong region selection can converge quickly to the wrong value. Wronskian normalization involves subtractive cancellation in some regions, so the code intentionally avoids it in the forward-recurrence path. Large static tables are hard to audit and can miss multiprecision-specific behavior.

## Test/Build Signals
Tests should sweep around table boundaries and the analytic predicate boundary, comparing against high-precision references. Important signals include policy iteration exhaustion, scaling correctness when companion functions are huge, and recurrence behavior for `a,b,z` just across zero-shift thresholds.
