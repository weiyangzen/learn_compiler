# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/isgreaterequal.hpp

## Purpose
This header implements constexpr-capable unordered-safe greater-than-or-equal comparison.

## Important APIs/Data Structures
The public API is templated `isgreaterequal(T1 x, T2 y)`.

## Control Flow
Constant evaluation returns false when either operand is NaN, otherwise evaluates `x >= y`. Runtime calls delegate to `std::isgreaterequal`.

## Dependencies
It depends on `ccmath/detail/config.hpp` and local `isnan.hpp`.

## Integration Points
It is part of the ccmath comparison predicate family included by `ccmath.hpp`.

## Risks
The header's `#error` text mentions `islessequal`, which can confuse diagnostics even though the guard/function are for `isgreaterequal`. Mixed-type comparisons rely on native operator behavior.

## Test/Build Signals
Signals include constexpr greater, equal, less, NaN, and mixed-type cases, plus runtime parity with `std::isgreaterequal`.
