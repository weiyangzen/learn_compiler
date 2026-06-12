# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/fdim.hpp

## Purpose
This header implements constexpr positive difference functions `fdim`, `fdimf`, and `fdiml`.

## Important APIs/Data Structures
Core APIs are `detail::fdim_impl<T>`, same-type floating `fdim(Real, Real)`, mixed-type `fdim(T1, T2)`, and float/long-double wrappers.

## Control Flow
In constant evaluation, NaN in either operand is returned as that operand. Otherwise `fdim_impl` returns `x - y` when `x > y`, or zero when `x <= y`. Runtime calls delegate to `std::fdim`. Mixed-type calls use Boost.Math promotion traits.

## Dependencies
It depends on `ccmath/detail/config.hpp`, Boost.Math promotion, and local `isnan.hpp`.

## Integration Points
It is included by `ccmath.hpp` and provides a constexpr counterpart to C99 `fdim`.

## Risks
Subtraction can overflow for finite large values, matching the broad risk of `std::fdim`. NaN payload preservation is limited to returning one of the original operands.

## Test/Build Signals
Signals include constexpr tests for ordered operands, equality, mixed types, NaN propagation, and runtime parity with `std::fdim`.
