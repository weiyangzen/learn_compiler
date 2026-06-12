# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner3_5.hpp

## Purpose

This generated header extends Boost.Math's unrolled rational evaluator to coefficient count 5. It keeps low-order cases direct and introduces the second-order Horner branch used by larger generated files.

## Important APIs and Data Structures

- `evaluate_rational_c_imp` overloads for `N == 0` through `N == 5`.
- Coefficient pointers `a` and `b` store numerator and denominator coefficients.
- The `N == 5` overload uses `x2`, reciprocal variables, and a four-element temporary array for grouped even/odd terms.

## Control Flow

Counts 0 through 4 use direct returns. Count 5 branches on whether `x` lies in `[-1, 1]`. Inside the interval, it groups terms by powers of `x*x`; outside the interval, it evaluates the reversed polynomial ratio with `z = 1/x`. Both paths combine even and odd accumulators and divide denominator from numerator.

## Dependencies

The file assumes Boost.Math config and type-trait definitions are already available from the including rational header. It does not include headers directly.

## Integration Points

This is an implementation detail under `boost::math::tools::detail` and is selected by compile-time rational evaluator dispatch when a five-term specialization is needed.

## Risks

Correctness depends on coefficient array length, coefficient order, and a nonzero evaluated denominator. The reciprocal path is not appropriate for `x == 0`, which is why the interval branch must catch zero. Generated-code consistency is also a maintenance risk.

## Test and Build Signals

Tests should instantiate all overloads, compare the five-term interval and reciprocal branches against a generic evaluator, and exercise `x` around `-1`, `0`, and `1`. GPU-enabled compilation is a relevant build signal.
