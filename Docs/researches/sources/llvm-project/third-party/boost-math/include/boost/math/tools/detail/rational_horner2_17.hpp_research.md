# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_17.hpp

## Purpose
Generated second-order Horner rational evaluator for fixed arrays up to arity 17.

## Important APIs/Data Structures
Defines templated `evaluate_rational_c_imp` overloads for tag values 0 through 17. The implementation stores temporary even/odd partials in local `V` values or generated `V t[4]` slots.

## Control Flow
Counts up to 4 use direct formulas. Counts 5 through 17 split the numerator and denominator into even and odd coefficient subsequences. For `x` in `[-1, 1]`, these subsequences are folded in `x2`; otherwise they are folded in `z2` after setting `z = 1 / x`.

## Dependencies
Requires Boost.Math macro definitions and `boost::math::integral_constant`. Coefficient arrays must be at least as long as the tag value and support arithmetic with `V`.

## Integration Points
This generated header belongs to the method-2 rational Horner sequence and provides tag-selected overloads through arity 17.

## Risks
The second-order transformation is more complex than linear Horner and depends on correct even/odd indexing. Denominator zeros are not diagnosed. Custom scalar types need compatible comparison and array element behavior.

## Test/Build Signals
Compile tests should instantiate tag 17 and at least one small direct-Horner tag. Runtime tests should compare against the generic loop evaluator with nonzero, varied denominator coefficients.
