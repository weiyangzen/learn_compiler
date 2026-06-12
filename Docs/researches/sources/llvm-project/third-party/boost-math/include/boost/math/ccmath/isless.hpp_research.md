# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/isless.hpp

## Purpose
This header implements constexpr-capable unordered-safe less-than comparison.

## Important APIs/Data Structures
The public API is templated `isless(T1 x, T2 y)`.

## Control Flow
During constant evaluation, it returns false if either operand is NaN, otherwise evaluates `x < y`. Runtime calls delegate to `std::isless`.

## Dependencies
It depends on `ccmath/detail/config.hpp` and local `isnan.hpp`.

## Integration Points
It is included by `ccmath.hpp` with the other comparison predicates.

## Risks
Mixed-type comparisons are not explicitly promoted before `x < y`. User-defined numeric types need compatible `isnan` and comparison operators.

## Test/Build Signals
Signals include constexpr less, equal, greater, NaN, and mixed-type cases, plus runtime parity with `std::isless`.
