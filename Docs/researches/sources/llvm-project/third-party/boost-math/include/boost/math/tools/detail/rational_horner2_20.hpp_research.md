# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_20.hpp

## Purpose
Largest generated method-2 rational evaluator in this set, supporting fixed-size rational functions through arity 20.

## Important APIs/Data Structures
Provides `evaluate_rational_c_imp` overloads for integral tags 0 through 20. Larger overloads use local `V` temporaries for `x2`, `z`, `z2`, and even/odd numerator and denominator accumulations.

## Control Flow
The header uses direct results for counts 0 and 1, direct Horner for counts 2 through 4, and second-order Horner for counts 5 through 20. Direct evaluation combines even and odd streams in powers of `x2`; reciprocal evaluation uses reversed streams in powers of `z2` and combines with `z`.

## Dependencies
Requires Boost.Math configuration macros and integral constant support. It is generated and intentionally has no standalone includes.

## Integration Points
This file is the method-2 generated endpoint through arity 20 and provides the family overloads for fixed coefficient counts.

## Risks
The high arity produces long generated expressions, so mistakes in generation would be subtle. Denominator zeros, invalid coefficient storage, and exceptional scalar values are not handled.

## Test/Build Signals
Compile should instantiate tags 4, 5, and 20 to cover both algorithm regions. Numeric tests should compare against a loop evaluator with large `x` values to exercise reciprocal second-order evaluation.
