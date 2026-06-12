# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner1_6.hpp

## Purpose
Generated method-1 rational Horner header that specializes fixed-size evaluation up to six coefficients.

## Important APIs/Data Structures
Exports only `evaluate_rational_c_imp` overloads in the Boost.Math detail namespace. The arity is represented by `boost::math::integral_constant<int, N>*`; numerator and denominator coefficients are raw pointer inputs.

## Control Flow
For `N == 0`, the result is zero; for `N == 1`, a constant ratio is returned. For `N == 2` through `6`, the code evaluates numerator and denominator as unrolled Horner polynomials. Values in `[-1, 1]` use `x`; values outside use reciprocal `z = 1 / x` and reversed coefficients.

## Dependencies
The file depends on configuration symbols supplied by `boost/math/tools/rational.hpp` and Boost.Math config headers. No local include statements appear in the generated header.

## Integration Points
The generated detail dispatch reaches these overloads by matching the integral arity tag to the fixed coefficient count.

## Risks
Branching relies on scalar comparison semantics. No explicit handling exists for NaN ordering, denominator zero, or coefficient arrays shorter than the tag count.

## Test/Build Signals
Compile should verify all overload tags through 6. Numeric tests should include `x` values in both branches and compare with the generic loop implementation in `rational.hpp`.
