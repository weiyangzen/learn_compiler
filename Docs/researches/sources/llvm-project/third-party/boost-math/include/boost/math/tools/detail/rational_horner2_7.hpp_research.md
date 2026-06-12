# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_7.hpp

## Purpose
Provides generated method-2 rational evaluation through coefficient count 7.

## Important APIs/Data Structures
The header defines `evaluate_rational_c_imp` overloads keyed by `boost::math::integral_constant<int, N>*`. Second-order overloads use local `V` working values for even and odd numerator/denominator components.

## Control Flow
Small counts are direct. Counts 5 through 7 use second-order Horner with a branch for direct versus reciprocal evaluation. In the direct path, even coefficients are accumulated in `x2` and odd coefficients are accumulated separately then multiplied by `x`; the reciprocal path mirrors this with reversed coefficients and `z`.

## Dependencies
Depends on Boost.Math macro annotations and integral constants from the include context. No external libraries are referenced in this generated header.

## Integration Points
This file is a method-2 generated detail member through arity 7 and participates in fixed-count rational dispatch.

## Risks
No checks exist for denominator zero or coefficient length. Custom scalar types must support comparisons and local temporary storage. Generated index mistakes would affect approximation accuracy.

## Test/Build Signals
Compile instantiation for arity 7 is the key build signal. Runtime tests should compare both `x = 0.25` and a reciprocal-path input such as `x = 4`.
