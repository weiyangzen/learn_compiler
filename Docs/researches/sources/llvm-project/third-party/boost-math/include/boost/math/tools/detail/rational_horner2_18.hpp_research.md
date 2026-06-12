# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_18.hpp

## Purpose
Generated method-2 fixed-size rational evaluator covering coefficient counts through 18.

## Important APIs/Data Structures
The header defines `evaluate_rational_c_imp` overloads using `boost::math::integral_constant<int, N>*` tag dispatch. Working state is limited to local `V` temporaries for squared variables and partial polynomial streams.

## Control Flow
Arity 0 returns zero, arity 1 returns a constant quotient, and arities 2 through 4 use direct Horner. Arity 5 through 18 uses second-order Horner with an in-range path based on `x2` and an out-of-range path based on `z = 1 / x` and `z2`.

## Dependencies
Depends on Boost.Math macro annotations and integral constant definitions supplied by the parent include. There are no independent includes.

## Integration Points
This file is the method-2 generated detail member through arity 18 and backs fixed-size rational evaluation through the shared overload contract.

## Risks
Generated long expressions can stress compiler diagnostics and are difficult to review manually. The denominator may evaluate to zero, and exceptional values follow the behavior of `V`.

## Test/Build Signals
Build with method 2 and instantiate an 18-coefficient rational. Verify against a simple reference for negative, positive, boundary, and large arguments.
