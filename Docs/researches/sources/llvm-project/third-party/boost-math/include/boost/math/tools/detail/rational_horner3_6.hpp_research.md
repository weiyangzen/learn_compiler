# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner3_6.hpp

## Purpose

This generated Boost.Math detail header provides rational function evaluation overloads for compile-time counts up to 6. It specializes the common rational evaluator with unrolled arithmetic.

## Important APIs and Data Structures

- `evaluate_rational_c_imp<T, U, V>` overloads for `N == 0` through `N == 6`.
- Raw numerator and denominator coefficient arrays are the only external data inputs.
- Larger overloads use `V` temporaries to evaluate grouped numerator and denominator terms.

## Control Flow

The first five overload shapes match sibling headers: zero, constant, and direct Horner forms through count 4, then second-order Horner for count 5. Count 6 also branches between an in-range `x*x` grouping and an out-of-range reciprocal grouping in `1/x`.

## Dependencies

There are no local includes. The file depends on the includer for `boost::math::integral_constant` and Boost.Math GPU/noexcept macros.

## Integration Points

The header integrates with generated rational evaluator dispatch and is not a standalone public API. It is intended to be included by the rational tools implementation that chooses the correct maximum-count header.

## Risks

The implementation trusts the caller's array sizes and denominator behavior. Arithmetic is intentionally unrolled, so edits are easy to get wrong and hard to audit manually. The branch on `[-1, 1]` is part of the overflow/conditioning strategy and should not be changed casually.

## Test and Build Signals

Signals include successful instantiation for all counts through 6, equality within tolerance against a reference evaluator across both branches, and compilation with types used by Boost.Math approximations.
