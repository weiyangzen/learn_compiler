# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/isgreater.hpp

## Purpose
This header implements constexpr-capable unordered-safe greater-than comparison.

## Important APIs/Data Structures
The public API is templated `isgreater(T1 x, T2 y)`.

## Control Flow
During constant evaluation, the function returns false if either operand is NaN, otherwise returns `x > y`. Runtime calls delegate to `std::isgreater`.

## Dependencies
It depends on `ccmath/detail/config.hpp` and local `isnan.hpp`.

## Integration Points
It is included by `ccmath.hpp` as part of the C99 comparison predicate set.

## Risks
The constant-evaluated path directly compares mixed types without explicit promotion. User-defined numeric types must support NaN checking and `>`.

## Test/Build Signals
Signals include constexpr ordered comparisons, equality, NaN operands, mixed types, and runtime parity with `std::isgreater`.
