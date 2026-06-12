# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_3.hpp

## Purpose
Small generated method-2 rational evaluator. Like neighboring small method-2 headers, it contains base direct-Horner specializations through arity 4 rather than stopping at the filename suffix.

## Important APIs/Data Structures
Defines `evaluate_rational_c_imp` overloads for tags 0 through 4. Inputs are raw coefficient pointers `a` and `b`, an evaluation value `x`, and a compile-time arity tag.

## Control Flow
The zero-count overload returns `0`, the one-count overload returns `a[0] / b[0]`, and counts 2 to 4 evaluate numerator and denominator with direct nested Horner expressions. No `x2`, `z`, or reciprocal branch appears in this file.

## Dependencies
Depends on Boost.Math macro definitions and `boost::math::integral_constant` from the parent context. It has no local includes or storage.

## Integration Points
This file is a small method-2 generated detail member that supplies base-case tag overloads through arity 4.

## Risks
Readers may expect only three coefficients from the name. Denominator zero and invalid pointer/length assumptions are unchecked. It should remain generated rather than manually maintained.

## Test/Build Signals
Build tests should instantiate the arity-4 overload even when this header is selected. Runtime checks can compare all small arities with a generic rational evaluator.
