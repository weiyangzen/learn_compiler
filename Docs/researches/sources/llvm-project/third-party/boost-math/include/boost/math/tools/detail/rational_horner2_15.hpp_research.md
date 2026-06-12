# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_15.hpp

## Purpose
Generated second-order Horner implementation for rational functions up to 15 coefficients.

## Important APIs/Data Structures
Defines `evaluate_rational_c_imp` overloads for integral tags 0 through 15. Larger overloads use local `V` temporaries representing even and odd numerator and denominator accumulators.

## Control Flow
Small arities return zero, constant ratio, or direct Horner ratios. For arity 5 and above, the implementation computes in powers of `x2` when `x` is within `[-1, 1]`; outside that range it switches to reciprocal powers using `z` and `z2`. The odd coefficient stream is multiplied by the first-order variable before combination.

## Dependencies
Requires `BOOST_MATH_GPU_ENABLED`, `BOOST_MATH_NOEXCEPT`, and `boost::math::integral_constant` from the including context. Arithmetic type `V` must support local temporaries, multiplication, addition, division, and comparisons.

## Integration Points
This file is a method-2 generated detail member through arity 15 and is reached through the shared arity-tag overload pattern.

## Risks
Potential risks are coefficient-index mistakes in generated even/odd streams, denominator singularities, and behavior differences for NaN or custom comparison types.

## Test/Build Signals
Compile method 2 with 15-element arrays. Numeric validation should include asymmetric coefficient arrays and both `x` magnitude branches.
