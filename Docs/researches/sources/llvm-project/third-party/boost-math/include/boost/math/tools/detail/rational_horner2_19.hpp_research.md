# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_19.hpp

## Purpose
Provides generated second-order Horner rational evaluation up to coefficient count 19.

## Important APIs/Data Structures
Exports the `evaluate_rational_c_imp` overload family in the Boost.Math detail namespace. Dispatch uses compile-time integral tags; coefficients are raw pointer ranges assumed to match the tag count.

## Control Flow
Counts 0 and 1 are special cases, counts 2 through 4 are direct Horner, and counts 5 through 19 use even/odd second-order Horner. The implementation switches between direct `x2` evaluation and reciprocal `z2` evaluation based on whether `x` lies in `[-1, 1]`.

## Dependencies
Requires Boost.Math configuration macros and `boost::math::integral_constant`. The scalar `V` must support default local temporaries if the generated overload uses the temporary-array form.

## Integration Points
This file is a method-2 generated detail member through arity 19 and is reached through fixed-count tag dispatch.

## Risks
Index ordering across 19 coefficients is the main correctness risk. No checks are made for denominator zeros or invalid coefficient pointers. NaN comparisons may select the reciprocal branch.

## Test/Build Signals
Compile should exercise the tag-19 overload. Numeric tests should compare with a non-generated evaluator and include both odd and even coefficient counts near the maximum.
