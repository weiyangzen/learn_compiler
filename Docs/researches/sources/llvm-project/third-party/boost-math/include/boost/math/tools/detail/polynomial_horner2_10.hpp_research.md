# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/polynomial_horner2_10.hpp

## Purpose
This machine-generated detail header supplies second-order Horner polynomial evaluation specializations for coefficient counts up to 10. It groups even and odd powers using `x2 = x * x` for larger counts.

## Important APIs/Data Structures
It defines `evaluate_polynomial_c_imp<T, V>` overloads for integral-constant tags `N = 0..10`. For `N >= 5`, bodies introduce a local `V x2` and split coefficients into even-power and odd-power chains.

## Control Flow
Tags `0..4` use the same direct/first-order expressions as the basic Horner variant. Tags `5..10` compute `x2`, evaluate even and odd coefficient chains in powers of `x2`, and combine the odd chain with a final multiplication by `x`.

## Dependencies
The file depends on external Boost.Math macros and `integral_constant` declarations. It has no local includes.

## Integration Points
It is selected by Boost.Math's polynomial backend when second-order Horner is configured for static coefficient tables of up to 10 coefficients.

## Risks
The include guard is order-based and matches other generated order-10 variants, so only one method variant should be included. Second-order grouping changes operation order and can produce last-bit differences from first-order Horner.

## Test/Build Signals
Tests should compare degree-nine public polynomial evaluation under method 2 against known values and against first-order/loop references with appropriate tolerances.
