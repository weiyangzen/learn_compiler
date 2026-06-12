# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/polynomial_horner2_11.hpp

## Purpose
This generated header provides second-order Horner polynomial evaluation overloads for coefficient counts up to 11.

## Important APIs/Data Structures
The detail API is `evaluate_polynomial_c_imp<T, V>` selected by `boost::math::integral_constant<int, N>*` for `N = 0..11`. For counts at least 5, it uses `V x2 = x * x` and separates even and odd coefficient progressions.

## Control Flow
Compile-time overload resolution selects a fixed expression. The `N = 11` specialization evaluates an even chain through `a[10], a[8], ..., a[0]`, an odd chain through `a[9], a[7], ..., a[1]`, and combines them as `even + odd * x`.

## Dependencies
It relies on Boost.Math configuration macros, GPU annotations, noexcept policy, and integral constants supplied by the polynomial implementation.

## Integration Points
This header is part of the second-order Horner backend used by `polynomial.hpp` when that method is selected and the coefficient count is at most 11.

## Risks
The raw pointer interface is unchecked. The different operation order versus first-order Horner can affect rounding and overflow behavior. Same-order include guards require disciplined method selection.

## Test/Build Signals
Test signals include tenth-degree polynomial evaluation under second-order Horner, comparison with independent references, and builds across compiler/GPU configurations that expand the annotation macros.
