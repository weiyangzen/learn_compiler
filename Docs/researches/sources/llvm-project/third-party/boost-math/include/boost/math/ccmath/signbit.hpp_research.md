# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/signbit.hpp

## Purpose
Provides constexpr-compatible `signbit` detection for floating-point and integral inputs, including signed zero and NaN support when bit casting is available.

## Important APIs/Data Structures
The public API is `signbit(Real)` plus an integral overload that casts to `double`. Internal bit-field structures model IEEE float, double, and supported long-double layouts. `BOOST_MATH_BIT_CAST` resolves to `std::bit_cast` or `__builtin_bit_cast` when usable.

## Control Flow
During constant evaluation, `detail::signbit_impl` either bit-casts into a layout-specific structure and reads the sign field, or falls back to assertions and comparison with zero. Runtime calls dispatch to `std::signbit`.

## Dependencies
Uses ccmath config, Boost endian and floating traits, assertions, `isnan`, and `abs`. It conditionally includes `<bit>` and has platform guards for Clang constexpr bit-cast limitations.

## Integration Points
Supports ccmath and Boost.Math special-case logic that must preserve sign for zeros, infinities, and complex branch cuts. Complex functions also depend on Boost's broader `signbit` special function machinery.

## Risks
Long-double layout support is platform-sensitive. Without constexpr bit cast support, NaN and signed-zero cases are asserted as unsupported in the fallback path. Bit-field ordering depends on endian macros.

## Test/Build Signals
Build tests should cover compilers with and without `std::bit_cast`, little and big endian assumptions where available, signed zero, negative finite values, NaNs, infinities, and long-double layout variants.
