# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/isnormal.hpp

## Purpose
This header provides constexpr-capable normal floating-value classification.

## Important APIs/Data Structures
The public API is templated `isnormal(T)`.

## Control Flow
Constant evaluation returns false for zero, infinity, NaN, and magnitudes below `numeric_limits<T>::min()`, and true otherwise. Runtime calls delegate to `std::isnormal`, casting integral inputs to `double`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, local `abs`, `isinf`, and `isnan`.

## Integration Points
It is included by the umbrella `ccmath.hpp` and shares classification infrastructure with `fpclassify`.

## Risks
For integral `T` in constant evaluation, `numeric_limits<T>::min()` means the lowest integer value for signed types, so integral behavior can differ from the runtime cast-to-double path. Floating behavior depends on correct `abs` and `numeric_limits`.

## Test/Build Signals
Signals include constexpr tests for normal floats, subnormals, zero, NaN, infinities, and integral values, plus runtime parity checks.
