# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/isunordered.hpp

## Purpose
This header implements constexpr-capable unordered comparison detection.

## Important APIs/Data Structures
The public API is templated `isunordered(T x, T y)`.

## Control Flow
Constant evaluation returns true when either operand is NaN. Runtime calls delegate to `std::isunordered`.

## Dependencies
It depends on `ccmath/detail/config.hpp` and local `isnan.hpp`.

## Integration Points
It is included by `ccmath.hpp` alongside ordered comparison predicates.

## Risks
The template requires both operands to have the same type, unlike some comparison wrappers in this directory. NaN detection limitations propagate directly to unordered results.

## Test/Build Signals
Signals include constexpr ordered pairs, one-NaN, two-NaN, and runtime parity with `std::isunordered`.
