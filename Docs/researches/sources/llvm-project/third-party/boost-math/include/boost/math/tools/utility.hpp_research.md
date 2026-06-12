# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/utility.hpp

## Purpose
This header provides Boost.Math `min`, `max`, and `swap` wrappers that work in normal C++ and GPU builds while avoiding macro substitution hazards.

## Important APIs/data structures
- `boost::math::min(a,b)` and `boost::math::max(a,b)` return the smaller or larger value.
- `boost::math::swap(a,b)` exchanges two values.
- All functions use `BOOST_MATH_PREVENT_MACRO_SUBSTITUTION`; GPU builds add `BOOST_MATH_GPU_ENABLED`.

## Control flow
Normal builds forward to `(std::min)`, `(std::max)`, and `(std::swap)`. GPU builds use direct ternary comparisons and a temporary variable for swap to avoid relying on standard library facilities unavailable on device.

## Dependencies
It depends on Boost.Math config. Non-GPU builds include `<utility>` for standard swap/min/max support; GPU builds avoid additional standard utility dependency.

## Integration points
These wrappers are used by Boost.Math code that must be portable across host and GPU compilation and resilient to platform headers that define `min` or `max` macros.

## Risks
GPU `swap` requires copy construction and assignment and lacks ADL customization. `min`/`max` return by value, so expensive types may copy. The ternary GPU implementation uses `operator<` and `operator>`, which may not mirror custom comparator behavior or handle NaNs the same way as specialized numeric utilities.

## Test/build signals
Tests should compile host and GPU branches, verify macro-substitution protection with `min`/`max` macros defined, and exercise custom numeric types where copy and comparison behavior matter.
