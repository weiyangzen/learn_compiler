# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/frexp.hpp

## Purpose
This header implements constexpr-capable `frexp`, `frexpf`, and `frexpl`.

## Important APIs/Data Structures
Key helpers are `detail::frexp_zero_impl<Real>` and `detail::frexp_impl<Real>`, with public floating and integral overloads.

## Control Flow
Constant evaluation returns zero, infinities, and NaNs through `frexp_zero_impl`, which writes exponent zero when the pointer is non-null. For finite nonzero inputs, `frexp_impl` tracks sign, repeatedly scales large values down by `2^32`, then by `2`, incrementing the binary exponent and returning the signed fraction. Runtime calls delegate to `std::frexp`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, local `isinf`, `isnan`, and `isfinite`.

## Integration Points
`frexp` is part of the ccmath decomposition set and is included by the umbrella header.

## Risks
The implementation only scales downward and may not handle very small subnormal inputs like a full `std::frexp`. The exponent pointer is checked in `frexp_impl` but not in `frexp_zero_impl`, so null-pointer special cases require attention.

## Test/Build Signals
Signals include constexpr decomposition tests for powers of two, fractional values, negative values, zero, subnormals, NaN/inf, null exponent pointers, and runtime parity with `std::frexp`.
