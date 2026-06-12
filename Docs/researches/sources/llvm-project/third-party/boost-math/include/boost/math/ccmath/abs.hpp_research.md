# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/abs.hpp

## Purpose
This header provides constexpr-capable absolute-value functions in `boost::math::ccmath`, mirroring C/C++ `abs`, `labs`, and `llabs`.

## Important APIs/Data Structures
Key APIs are `detail::abs_impl<T>`, `abs(T)`, `labs(long)`, and `llabs(long long)`. Signed and unsigned overloads are split with `std::enable_if_t`.

## Control Flow
The public signed overload calls the constexpr implementation only under `BOOST_MATH_IS_CONSTANT_EVALUATED`; otherwise it delegates to `std::abs`. `abs_impl` preserves NaN, converts negative zero to positive zero, asserts against the minimum signed integer before negation, and returns `x >= 0 ? x : -x`. The unsigned overload permits only values convertible to `int`; larger unsigned types trigger a `static_assert`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, Boost.Math assertions, and local `isnan`/`isinf` support.

## Integration Points
Many other `ccmath` functions use this header for zero checks, magnitude comparisons, and finite/special-case handling.

## Risks
The signed minimum value path relies on an assertion rather than a recoverable result. The unsigned overload intentionally rejects some standard-looking calls to avoid undefined behavior. Recursive include relationships with `isnan`/`isinf` make include guards important.

## Test/Build Signals
Signals include C++17 compilation, constexpr tests for signed, floating, NaN, signed zero, and unsigned inputs, plus runtime delegation matching `std::abs`.
