# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_11.hpp

## Purpose
Generated method-2 rational evaluator for fixed arrays up to coefficient count 11, using second-order Horner structure for larger arities.

## Important APIs/Data Structures
The header exports the detail overload family `evaluate_rational_c_imp<T,U,V>` selected by `boost::math::integral_constant<int, N>*`. It uses scalar temporaries for `x2`, `z`, `z2`, and, in this generated style, a four-element `V` temporary array for partial numerator and denominator accumulators.

## Control Flow
Arity 0 returns zero, 1 returns a constant ratio, and 2 through 4 are direct Horner expressions. Arity 5 through 11 uses a branch: for `x` in `[-1, 1]`, even and odd coefficient subsequences are accumulated in `x2`; outside that interval, reversed subsequences are accumulated in `z2` and combined with `z`.

## Dependencies
Requires Boost.Math config macros and integral constant support. The local array means `V` must be usable as an automatic array element type.

## Integration Points
This file is a method-2 generated detail member through arity 11; fixed coefficient count is represented by the integral tag.

## Risks
Coefficient indexing across even and odd streams is the main maintenance risk. NaN comparisons and zero denominators are not specially handled.

## Test/Build Signals
Build checks should cover instantiation of tag 11. Numeric tests should include odd and even arities, large `x`, and a reference comparison to catch even/odd stream swaps.
