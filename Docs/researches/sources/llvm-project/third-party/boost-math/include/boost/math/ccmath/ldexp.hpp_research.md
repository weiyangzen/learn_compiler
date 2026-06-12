# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/ldexp.hpp

## Purpose
This header implements constexpr-capable exponent scaling functions `ldexp`, `ldexpf`, and `ldexpl`.

## Important APIs/Data Structures
The core helper is `detail::ldexp_impl<Real>(Real arg, int exp)`, with public floating and integral overloads plus float/long-double wrappers.

## Control Flow
Constant evaluation preserves zero, infinity, and NaN. For finite nonzero inputs, `ldexp_impl` multiplies by two until a positive exponent reaches zero or divides by two until a negative exponent reaches zero. Runtime calls delegate to `std::ldexp`. Integral arguments are cast to `double`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, `<stdexcept>`, and local `abs`, `isinf`, and `isnan`.

## Integration Points
It is part of the ccmath decomposition/scaling group and is included by `ccmath.hpp`.

## Risks
Loop count is linear in `abs(exp)`, which can be expensive for large exponents at compile time. Overflow/underflow behavior arises naturally from repeated arithmetic rather than explicit range handling.

## Test/Build Signals
Signals include constexpr positive and negative exponent scaling, zero, NaN, infinity, overflow/underflow boundaries, integral inputs, and runtime parity with `std::ldexp`.
