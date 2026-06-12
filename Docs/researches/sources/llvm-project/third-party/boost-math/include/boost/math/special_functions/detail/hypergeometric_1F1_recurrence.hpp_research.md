# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_recurrence.hpp

## Purpose
This header defines three-term recurrence coefficients and higher-level recurrence algorithms for shifting `1F1(a,b,z)` in `a`, in `b`, and jointly in `a` and `b`. It supports evaluation for negative `a` and difficult negative-parameter regions.

## Important APIs/Data Structures
Coefficient functors are `hypergeometric_1F1_recurrence_a_coefficients`, `hypergeometric_1F1_recurrence_b_coefficients`, `hypergeometric_1F1_recurrence_small_b_coefficients`, and `hypergeometric_1F1_recurrence_a_and_b_coefficients`; each returns a `boost::math::tuple<T,T,T>` of recurrence coefficients. Active evaluators are `hypergeometric_1F1_backward_recurrence_for_negative_a` and `hypergeometric_1F1_backwards_recursion_on_b_for_negative_a`. Additional derived recurrences are archived under `#if 0`.

## Control Flow
The negative-`a` backward recurrence separates the integer and fractional parts of `a`, computes one or two seed values through `hypergeometric_1F1_imp`, aligns scaling, then calls `apply_recurrence_relation_backward`. The negative-`a`/backward-on-`b` routine shifts `a` and `b` into a stable region, computes seed values, applies phases of backward recurrence on `a`, joint `a+b`, and finally `b`, converting between adjacent forms with A&S 13.4.3 identities.

## Dependencies
It includes `modf.hpp`, `next.hpp`, `boost/math/tools/recurrence.hpp`, and `hypergeometric_pFq_checked_series.hpp`. It relies on forward declarations of `hypergeometric_1F1_imp` and policy iteration controls.

## Integration Points
Many other headers use these coefficient functors for ratio calculation and recurrence shifts. This file is central to the `1F1` dispatcher and to the ratio methods in `hypergeometric_1F1_by_ratios.hpp` and `hypergeometric_1F1_large_abz.hpp`.

## Risks
Recurrence direction is numerically delicate; using the wrong direction can amplify the dominant solution. Shifts are bounded by policy iteration limits and may fall back to checked series that can also fail. Special cases around `ak - 1 == b`, small `b`, and zero recurrence coefficients are explicitly handled but remain fragile.

## Test/Build Signals
Tests should compare recurrence-shifted values to direct high-precision results for negative integer, noninteger, and near-integer `a`; small and negative `b`; and large `z`. Instrumented tests should force each recurrence phase and confirm `log_scaling` is preserved.
