# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner3_4.hpp

## Purpose

This generated detail header provides the unrolled rational evaluator used for small coefficient counts in Boost.Math. The file is a compile-time specialization bucket and contains overloads through count 4.

## Important APIs and Data Structures

- `evaluate_rational_c_imp(const T* a, const U* b, const V& x, const boost::math::integral_constant<int, N>*)` for `N == 0` through `N == 4`.
- Raw coefficient pointers carry numerator and denominator terms.
- `V` is the evaluation type and return type.

## Control Flow

Dispatch is encoded in overload resolution on the `integral_constant` pointer. The zero-count overload returns `0`; the one-count overload divides constants; the two-, three-, and four-count overloads use nested Horner expressions for numerator and denominator before forming the quotient.

## Dependencies

This header relies on declarations supplied by the parent rational evaluator: Boost.Math namespace setup, `integral_constant`, `BOOST_MATH_GPU_ENABLED`, and `BOOST_MATH_NOEXCEPT`. It does not include standard or Boost headers itself.

## Integration Points

It plugs into Boost.Math's generated rational-evaluation family and is expected to be included, not used directly by application code. Its namespace placement marks it as implementation detail.

## Risks

The raw pointers are trusted, so undersized arrays or invalid pointers are undefined behavior. Denominator evaluation may be zero. Since this is generated code, manual divergence from the generator can create inconsistent behavior across adjacent rational Horner headers.

## Test and Build Signals

Signals include successful header inclusion through the public rational evaluator, instantiation for counts 0 through 4, and numeric agreement with a reference Horner implementation for multiple arithmetic types and representative `x` values.
