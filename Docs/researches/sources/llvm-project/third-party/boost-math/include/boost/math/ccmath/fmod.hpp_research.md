# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/fmod.hpp

## Purpose
This header implements constexpr-capable floating remainder functions `fmod`, `fmodf`, and `fmodl`.

## Important APIs/Data Structures
The helper `detail::fmod_impl<T>` performs repeated subtraction for same-sign magnitudes. Public APIs include same-type floating, mixed-type promoted, and float/long-double wrapper overloads.

## Control Flow
Constant evaluation handles zero dividend, infinite dividend, zero divisor, infinite divisor, and NaN cases first. Otherwise it calls `fmod_impl`, which returns zero when operands are equal or subtracts `y` from `x` until `x < y`. Runtime calls delegate to `std::fmod`.

## Dependencies
It depends on `<cstdint>`, Boost.Math promotion, and local `abs`, `isinf`, `isnan`, and `isfinite`.

## Integration Points
It is included by `ccmath.hpp` and provides a constexpr counterpart to C/C++ `fmod`.

## Risks
The repeated-subtraction implementation is slow for large quotients and does not visibly normalize negative operands before looping, so negative-input behavior deserves focused tests. Special-case ordering controls NaN/inf semantics.

## Test/Build Signals
Signals include constexpr tests for zero, equality, finite/infinite, NaN, positive and negative operand combinations, mixed types, and runtime parity with `std::fmod`.
