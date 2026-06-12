# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_13.hpp

## Purpose
Generated second-order rational Horner header supporting fixed-size rational functions through arity 13.

## Important APIs/Data Structures
Provides `evaluate_rational_c_imp` overloads in the detail namespace. Dispatch uses `boost::math::integral_constant<int, N>*`; data inputs are raw numerator and denominator coefficient pointers.

## Control Flow
Counts 0 and 1 are trivial, and counts 2 through 4 use ordinary Horner. Counts 5 through 13 use second-order Horner: even-index and odd-index coefficients are evaluated in powers of `x2` or `z2`, combined with `x` or `z`, and then divided.

## Dependencies
Requires Boost.Math config macros for GPU/noexcept and integral constant dispatch. It is a generated header with no direct include statements.

## Integration Points
This file is a method-2 generated implementation detail through arity 13 and shares the family overload contract.

## Risks
Even/odd combination must exactly preserve polynomial semantics. No safeguards exist for singular denominators, invalid pointer inputs, or scalar types lacking ordered comparison with integer literals.

## Test/Build Signals
Tests should compile arity 13 and compare against direct polynomial division for randomly chosen coefficients. Include large arguments to exercise reciprocal second-order evaluation.
