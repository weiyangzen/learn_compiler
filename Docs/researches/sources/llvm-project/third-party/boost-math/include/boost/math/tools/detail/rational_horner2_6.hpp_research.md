# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_6.hpp

## Purpose
Generated second-order rational Horner evaluator supporting arities through 6.

## Important APIs/Data Structures
Defines the `evaluate_rational_c_imp` overload set for tags 0 through 6. Larger overloads use local `V` temporaries to hold squared variables and partial even/odd accumulations.

## Control Flow
Counts 0 to 4 use direct base behavior. Counts 5 and 6 branch on `x` range and evaluate separated even and odd coefficient streams in either `x2` or reciprocal `z2`, combining the odd stream with `x` or `z` before division.

## Dependencies
Requires Boost.Math configuration macros and `boost::math::integral_constant`. The file assumes coefficient pointer validity and same numerator/denominator length.

## Integration Points
This file is a method-2 generated detail member through arity 6 and is called through the shared fixed-count overload pattern.

## Risks
The even/odd expression differs between odd and even arities, increasing index-order risk. No explicit handling for denominator zeros or NaN comparisons is present.

## Test/Build Signals
Compile should instantiate arities 5 and 6. Numeric tests should use nonsymmetric coefficient arrays to catch stream-order regressions.
