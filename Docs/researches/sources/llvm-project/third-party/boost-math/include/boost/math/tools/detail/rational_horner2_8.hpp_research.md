# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_8.hpp

## Purpose
Generated second-order Horner rational evaluator for fixed coefficient arrays through size 8.

## Important APIs/Data Structures
Defines template overloads of `evaluate_rational_c_imp` for arities 0 through 8. Uses raw pointers for coefficients and local scalar temporaries; no public data structure is added.

## Control Flow
Counts 0 to 4 use direct formulas. Counts 5 to 8 split coefficients into even and odd streams, evaluate them in powers of `x2` for inputs in `[-1, 1]`, or in powers of `z2` for inputs outside that interval. The streams are recombined and numerator is divided by denominator.

## Dependencies
Requires Boost.Math config macros, `BOOST_MATH_NOEXCEPT`, and integral constant tag dispatch. Coefficients must be arithmetic-compatible with `V`.

## Integration Points
This file is a method-2 generated detail member through arity 8 and is used behind fixed-count rational dispatch.

## Risks
Even arity recombination differs subtly from odd arity recombination, making tests important. Denominator singularities and exceptional arithmetic are not guarded.

## Test/Build Signals
Compile with eight-element arrays under method 2. Compare with a loop evaluator for in-range, boundary, and out-of-range inputs.
