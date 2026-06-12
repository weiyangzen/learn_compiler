# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/floor.hpp

## Purpose
This header implements constexpr-capable `floor`, `floorf`, and `floorl`.

## Important APIs/Data Structures
Key helpers are `detail::floor_pos_impl<T>`, `floor_neg_impl<T>`, and `floor_impl<T>`, plus public floating and integral overloads.

## Control Flow
Constant-evaluated calls preserve zero, infinity, and NaN, then dispatch to positive or negative implementations. Positive inputs double an integer-like result until it exceeds the argument, then decrement; very large values above `1 / epsilon` are returned unchanged. Negative inputs double downward and then adjust to the mathematical floor. Runtime calls delegate to `std::floor`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, local `abs`, `isinf`, `isnan`, and `<limits>`.

## Integration Points
`ceil.hpp` depends directly on this file, and many constexpr rounding/remainder routines depend on floor-style behavior.

## Risks
The loop-based constexpr implementation can be expensive for large but below-threshold magnitudes. Integral overloads cast to `double`, which can lose precision for large integers.

## Test/Build Signals
Signals include constexpr coverage for positive/negative fractions, exact integers, large magnitudes, signed zero, infinities, NaNs, and runtime comparison to `std::floor`.
