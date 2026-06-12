# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner3_10.hpp

## Purpose
Generated method-3 rational evaluator for coefficient counts through 10. It uses second-order Horner organization with explicit temporaries, aiming to control expression size and evaluation ordering.

## Important APIs/Data Structures
Defines `boost::math::tools::detail::evaluate_rational_c_imp` overloads for integral tags 0 through 10. For arities 5 and above, it uses local variables `x2`, `z`, `z2`, and a four-element `V t[4]` array representing numerator-even, numerator-odd, denominator-even, and denominator-odd partials.

## Control Flow
Counts 0 and 1 are trivial; counts 2 through 4 are direct Horner. Counts 5 through 10 branch on `(-1 <= x) && (x <= 1)`. The in-range path builds partials with repeated multiplication by `x2`, then combines odd partials with `x`. The out-of-range path reverses coefficient order, uses `z = 1 / x` and `z2 = 1 / (x * x)`, and combines with `z`.

## Dependencies
Relies on Boost.Math macros for GPU/noexcept annotation and `boost::math::integral_constant`. It assumes `V` can be stored in an automatic array and supports the required arithmetic.

## Integration Points
This file is a method-3 generated detail member through arity 10 and shares the rational Horner arity-tag overload contract.

## Risks
The file shares the include guard form `BOOST_MATH_TOOLS_RAT_EVAL_10_HPP` with same-order method-2 generated headers, so build configurations should not include both method variants for the same order in one translation unit. Denominator zeros and generated index mistakes are also risks.

## Test/Build Signals
Compile with method 3/max order 10 and instantiate arities 4, 5, and 10. Numeric tests should compare against the generic loop evaluator for direct and reciprocal branches.
