# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner3_12.hpp

## Purpose
This machine-generated Boost.Math detail header supplies inline rational polynomial evaluators for compile-time coefficient counts through `N = 12`. The include guard is `BOOST_MATH_TOOLS_RAT_EVAL_12_HPP`. It is part of the generated second-order Horner implementation family used to compute `a(x) / b(x)` while reducing overflow risk for large inputs by switching to a reciprocal formulation.

## Important APIs and Data Structures
- Primary function family: `evaluate_rational_c_imp(const T* a, const U* b, const V& x, const boost::math::integral_constant<int, N>*)`.
- Overloads in this file cover `N = 0` through `N = 12`; the integer constant pointer is only a dispatch tag.
- Coefficients are stored in caller-owned raw arrays. `a[i]` represents numerator coefficients and `b[i]` denominator coefficients in increasing power order.
- Larger overloads use `V t[4]` to hold even numerator, odd numerator, even denominator, and odd denominator chains.

## Control Flow
The first five overloads are linear, direct returns: zero-length returns `0`, one coefficient returns a constant quotient, and counts `2` through `4` use nested Horner expressions. Starting at `N = 5`, each overload selects between an inside-interval branch and an outside-interval branch. The inside branch groups terms by powers of `x2`; the outside branch reverses the coefficient traversal with `z` and `z2`. Both branches finally combine even and odd chains and divide numerator by denominator.

## Dependencies
The file has no explicit includes and relies on its includer for Boost.Math configuration macros and `boost::math::integral_constant`. Type `V` must support arithmetic, comparisons against integer literals, and conversion from the coefficient types. The `BOOST_MATH_GPU_ENABLED` decoration means the body must remain acceptable to host/device compilers supported by Boost.Math.

## Integration Points
Callers integrate this header by instantiating `evaluate_rational_c_imp` inside `boost::math::tools::detail` with a matching `integral_constant<int, N>` tag. It is likely selected by a wrapper that maps coefficient array size to a generated header with sufficient overload coverage. It must remain signature-compatible with neighboring generated headers because overload resolution depends on identical templates with different `N` coverage.

## Risks
The code performs unchecked raw-array indexing through `a[11]` and `b[11]` in the largest overload, so caller-provided sizes are part of the contract. The denominator may become zero or underflow, and this header does not guard that case. The branch condition assumes `x` has total-order-like comparison behavior; NaN-like values can force the reciprocal branch because both comparisons may be false. Since this is generated code, hand changes can create subtle inconsistency with other arity headers.

## Test and Build Signals
Compilation should exercise all overloads `N = 0..12` under the same macro environment used by Boost.Math. Numeric tests should compare results with a simple reference rational evaluator for small, moderate, and large `x`, including values just inside and outside `[-1, 1]`. Build confidence comes from downstream headers that include this file without missing macro definitions and from GPU/device compilation when the Boost.Math GPU path is enabled.
