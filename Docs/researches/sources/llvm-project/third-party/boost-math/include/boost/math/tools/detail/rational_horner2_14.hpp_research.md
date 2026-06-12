# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_14.hpp

## Purpose
Implements generated method-2 rational evaluation through coefficient count 14.

## Important APIs/Data Structures
The central API is the overloaded template `evaluate_rational_c_imp`. Tags are `boost::math::integral_constant<int, N>*`, and the local working state consists of scalar powers plus partial accumulators for numerator and denominator even/odd streams.

## Control Flow
For small counts the code uses direct Horner expressions. For counts 5 through 14 it branches by input range. The direct branch computes second-order Horner in `x2`; the reciprocal branch computes the same rational function in `z` and `z2` with coefficient order reversed.

## Dependencies
Depends on macros and type aliases supplied by Boost.Math. The header is not self-contained and is expected to be included from the rational tools header.

## Integration Points
This file is selected within the generated method-2 detail family by configured order and reached by integral-tag dispatch.

## Risks
Generated formula size grows with arity, increasing the chance that regeneration bugs would be hard to spot. No runtime checks exist for denominator zeros or mismatched coefficient storage.

## Test/Build Signals
Build signals include successful instantiation of tag 14 under method 2. Runtime tests should verify both even and odd arities and compare to a loop-based rational evaluator.
