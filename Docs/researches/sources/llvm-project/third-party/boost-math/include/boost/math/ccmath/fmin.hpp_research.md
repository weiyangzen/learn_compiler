# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/fmin.hpp

## Purpose
This header implements constexpr-capable minimum functions `fmin`, `fminf`, and `fminl`.

## Important APIs/Data Structures
It defines `detail::fmin_impl<T>`, same-type floating overloads, mixed-type overloads using Boost.Math promotion traits, and float/long-double wrappers.

## Control Flow
Constant evaluation returns the non-NaN operand when exactly one operand is NaN; otherwise it compares `x < y` and returns the smaller value. Runtime calls delegate to `std::fmin`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, `boost/math/tools/promotion.hpp`, and local `isnan.hpp`.

## Integration Points
It is included by `ccmath.hpp` and pairs with `fmax.hpp` for constexpr bound and clamp-style algorithms.

## Risks
Equal-value and signed-zero behavior follows the local comparison helper. Mixed-type promotion can alter the exact type and value representation before comparison.

## Test/Build Signals
Signals include constexpr tests for ordered pairs, equal pairs, signed zeros, mixed numeric types, NaN handling, and runtime parity with `std::fmin`.
