# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_12.hpp

## Purpose
Provides generated second-order Horner rational evaluation for counts up to 12.

## Important APIs/Data Structures
Defines `evaluate_rational_c_imp` overloads for tag values 0 through 12. The larger overloads split numerator and denominator into even and odd coefficient accumulations using `V` temporaries.

## Control Flow
The first four non-empty counts are simple direct Horner evaluations. From count 5 through 12, the implementation computes `x2 = x * x` for in-range values and combines even/odd streams as a rational expression. For `|x| > 1`, it uses `z = 1 / x` and `z2 = 1 / (x * x)` with reversed coefficient order.

## Dependencies
Depends on Boost.Math annotations and `boost::math::integral_constant`. It assumes arithmetic compatibility between coefficient types and `V`.

## Integration Points
This file integrates with the method-2 generated detail family and provides overloads through arity 12.

## Risks
The generated second-order formulas are harder to audit than plain Horner. Denominator zero and exceptional numeric values are not guarded. Custom `V` types must support local temporaries and comparisons.

## Test/Build Signals
Compile with method 2 and instantiate a 12-element numerator and denominator. Validate against the generic loop evaluator, especially at the transition from direct to second-order arities.
