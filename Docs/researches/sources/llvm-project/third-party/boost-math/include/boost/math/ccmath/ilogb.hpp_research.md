# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/ilogb.hpp

## Purpose
This header implements constexpr-capable integer binary-exponent extraction functions `ilogb`, `ilogbf`, and `ilogbl`.

## Important APIs/Data Structures
It exposes floating and integral overloads of `ilogb`, plus float and long-double wrappers. It uses standard result constants `FP_ILOGB0`, `FP_ILOGBNAN`, and `INT_MAX`.

## Control Flow
Constant-evaluated calls return `FP_ILOGB0` for zero, `INT_MAX` for infinity, `FP_ILOGBNAN` for NaN, and otherwise cast local `logb(arg)` to `int`. Runtime calls delegate to `std::ilogb`. Integral inputs are cast to `double`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, local `logb`, `isinf`, `isnan`, and `abs`.

## Integration Points
It is included by `ccmath.hpp` and relies on the local constexpr `logb` implementation outside this work item.

## Risks
Accuracy and special handling depend on `logb.hpp`. Large integral casts to `double` can lose precision before exponent extraction.

## Test/Build Signals
Signals include constexpr zero, NaN, infinity, normal, subnormal, power-of-two, and integral tests, plus runtime parity with `std::ilogb`.
