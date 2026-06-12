# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_5.hpp

## Purpose
First method-2 generated header in this group that includes a second-order Horner specialization, covering arities through 5.

## Important APIs/Data Structures
Defines `evaluate_rational_c_imp` overloads for tags 0 through 5. The arity-5 overload introduces squared-variable evaluation with local `V` temporaries for numerator and denominator streams.

## Control Flow
Arities 0 through 4 use the base direct paths. Arity 5 branches on `[-1, 1]`: the direct path computes even coefficients in `x2` and odd coefficients multiplied by `x`; the reciprocal path computes the reversed equivalent using `z` and `z2`.

## Dependencies
Depends on Boost.Math macro and tag definitions supplied before inclusion. Arithmetic requires `V` operations for multiplication, addition, division, and comparisons.

## Integration Points
This file is a method-2 generated detail member through arity 5; fixed coefficient length maps to the matching integral tag.

## Risks
Arity 5 is the algorithm transition point, so index mapping between direct Horner and even/odd form is a key risk. Denominator zero remains unchecked.

## Test/Build Signals
Tests should specifically compare arity 4 and arity 5 outputs against a reference evaluator, including `x = 0.5` and a large value such as `x = 10`.
