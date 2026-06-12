# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner1_4.hpp

## Purpose
Generated first-order Horner rational evaluator for fixed coefficient arrays through count 4.

## Important APIs/Data Structures
Defines template overloads of `evaluate_rational_c_imp` for tags 0, 1, 2, 3, and 4. It works entirely with raw coefficient pointers and scalar temporaries.

## Control Flow
Counts 0 and 1 are direct returns. Counts 2 through 4 use an `if` on `(-1 <= x) && (x <= 1)`. The true branch folds coefficients from highest index down by repeated multiply-add in `x`; the false branch folds from lowest index upward in `z = 1 / x`, then divides numerator by denominator.

## Dependencies
Depends on Boost.Math config macros and `boost::math::integral_constant` already being visible. The file is header-only and has no own includes.

## Integration Points
This file integrates with the method-1 generated detail family and provides fixed-arity overloads through count 4.

## Risks
Unrolled expressions must preserve exact coefficient order. Denominator zeros propagate as normal arithmetic exceptions or infinities depending on `V`. The file is generated and should be regenerated rather than edited.

## Test/Build Signals
Instantiate method 1 with four coefficients and compare against a straightforward loop evaluator. Include cases at `x = -1`, `x = 1`, and `x = 2` to cover both branches.
