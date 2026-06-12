# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/polynomial_horner1_11.hpp

## Purpose
This generated header provides first-order Horner evaluator overloads for fixed coefficient counts through 11.

## Important APIs/Data Structures
It contributes `evaluate_polynomial_c_imp<T, V>` overloads for tags `N = 0..11`. The largest overload reads `a[10]` as the leading coefficient.

## Control Flow
The caller-selected tag maps directly to one unrolled function body. For `N = 11`, the expression performs ten multiply-add stages in Horner order.

## Dependencies
This file depends on the polynomial implementation's prior includes for macros and integral constants.

## Integration Points
It is part of the generated first-order Horner family used by `polynomial.hpp` for compile-time-sized coefficient arrays.

## Risks
The generated expression is long and sensitive to accidental edits. Runtime safety depends on callers passing a coefficient array with at least the tagged count.

## Test/Build Signals
Tests should exercise tenth-degree polynomial values, ensure lower overloads are still resolvable, and compare output against a loop reference.
