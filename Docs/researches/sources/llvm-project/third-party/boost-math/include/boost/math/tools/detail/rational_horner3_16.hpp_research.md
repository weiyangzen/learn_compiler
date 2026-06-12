# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner3_16.hpp

## Purpose
This machine-generated header defines Boost.Math detail overloads for second-order Horner rational evaluation through `N = 16`. It evaluates numerator and denominator coefficient arrays as a quotient and uses an arity-specific unrolled body for each supported coefficient count. The include guard is `BOOST_MATH_TOOLS_RAT_EVAL_16_HPP`.

## Important APIs and Data Structures
- API surface: `BOOST_MATH_GPU_ENABLED inline V evaluate_rational_c_imp(...) BOOST_MATH_NOEXCEPT(V)`.
- Overloads are selected by `boost::math::integral_constant<int, N>` and exist for `N = 0..16`.
- Coefficients are raw arrays `a` and `b`, with no size metadata.
- Second-order overloads use `V x2`, `V z`, `V z2`, and `V t[4]` as temporary state.

## Control Flow
For `N < 5`, control flow is a single return statement per overload. From `N = 5` onward, each overload tests the interval `[-1, 1]`. In the inside branch, high-to-low coefficient groups are accumulated with repeated multiplication by `x2`; in the outside branch, low-to-high groups are accumulated using reciprocal powers. Even and odd chains are recombined immediately before dividing the numerator result by the denominator result.

## Dependencies
The file has no direct include dependencies but assumes the broader Boost.Math include environment. It needs the Boost.Math integral constant type and macro definitions for GPU and noexcept handling. `V` must be a type that can be compared with integer literals and can perform the required arithmetic without violating device-function restrictions when applicable.

## Integration Points
This header is part of the generated `boost/math/tools/detail` rational Horner family. Higher-level code should use a public wrapper rather than calling it directly, but the wrapper's compile-time dispatch depends on these overload signatures. The largest supported tag in this file is `16`, so callers needing larger arities must include a larger generated sibling.

## Risks
The largest specialization reads up to coefficient index `15`; malformed callers can cause out-of-bounds reads. Division by zero and floating exceptions are not handled here. Numeric behavior can differ across host and device compilers if `V` is a custom or extended precision type. Generated-code maintenance is a risk because any local manual correction may be overwritten or may fail to propagate to sibling headers.

## Test and Build Signals
Compile-time coverage should instantiate `evaluate_rational_c_imp` for each supported `N`. Runtime numeric checks should compare against a reference implementation across both branch domains, with attention to denominator values near zero. Device builds, if enabled in the containing Boost.Math configuration, are an important signal because the functions are marked GPU-enabled.
