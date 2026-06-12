# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner3_20.hpp

## Purpose

This generated detail header provides fixed-size rational function evaluation kernels for coefficient counts up to 20. It is part of Boost.Math's rational evaluation implementation and avoids runtime loops by selecting an overload with `boost::math::integral_constant<int, N>`.

## Important APIs and Data Structures

- `evaluate_rational_c_imp(const T* a, const U* b, const V& x, const boost::math::integral_constant<int, N>*)` for `N == 0` through `N == 20`.
- Coefficient arrays `a` and `b` represent numerator and denominator coefficients in ascending powers.
- Local `V t[...]`, `x2`, `z`, and `z2` temporaries implement second-order Horner grouping for larger `N`.

## Control Flow

Orders 0 through 4 are direct polynomial/rational expressions. Orders 5 through 20 branch on `-1 <= x && x <= 1`: the small-argument path evaluates grouped even/odd powers in `x` and `x*x`, while the large-argument path evaluates a reversed form in `z = 1/x` and `z2 = 1/(x*x)`. Both paths combine numerator and denominator partials and return their quotient.

## Dependencies

The file assumes the including header has already provided `BOOST_MATH_GPU_ENABLED`, `BOOST_MATH_NOEXCEPT`, and `boost::math::integral_constant`. It declares only within `boost::math::tools::detail` and has no direct includes.

## Integration Points

This header is consumed by the public rational-evaluation machinery, which dispatches to the right generated file and overload for a compile-time coefficient count. The GPU/noexcept annotations let the same kernels participate in host and supported device builds.

## Risks

Array bounds are unchecked and depend on the caller passing at least `N` coefficients for both arrays. Denominator zeros propagate to division behavior. The reciprocal path magnifies issues near zero, so the branch boundary is important for numerical stability. Because the file is machine generated, hand edits risk drifting from sibling generated headers.

## Test and Build Signals

Build coverage should instantiate every overload from 0 to 20 for representative coefficient types and argument types. Runtime signals include agreement with a generic rational evaluator over small, boundary, and large `x` values, plus GPU compilation where Boost.Math GPU support is enabled.
