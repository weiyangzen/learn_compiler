# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/sqrt.hpp

## Purpose
Provides a constexpr square-root implementation for floating types, with runtime delegation to `std::sqrt`.

## Important APIs/Data Structures
The main API is `sqrt(Real)`, with an integral overload returning `double`. Internal helpers `sqrt_impl`, `sqrt_impl_1`, and `sqrt_impl_2` implement Newton iteration recursively.

## Control Flow
For constant evaluation, NaN, positive infinity, and zero return unchanged. Negative infinity returns quiet NaN. Other values enter Newton iteration starting from `x` when `x > 1`, otherwise `1`. Runtime calls use `std::sqrt`.

## Dependencies
Uses ccmath config, `abs`, `isnan`, `isinf`, and Boost's constant-evaluation support.

## Integration Points
Part of the ccmath primitive set and used by constexpr algorithms needing square roots without relying on C++ standard-library constexpr support.

## Risks
Negative finite inputs are not specially checked before Newton iteration, so domain behavior for those values should be audited. Recursive iteration termination depends on monotonic comparison `!(s < s2)`.

## Test/Build Signals
Builds when ccmath is enabled. Tests should include perfect squares, fractions, zero, negative zero, positive infinity, negative infinity, NaN, negative finite values, and integral overloads.
