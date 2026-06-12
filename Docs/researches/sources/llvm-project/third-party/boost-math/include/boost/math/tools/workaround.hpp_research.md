# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/workaround.hpp

## Purpose
This header wraps `fmod` to work around a Darwin long-double bug where `std::fmod(1185.0L, 1.5L)` can return NaN on platforms with 106-bit long-double mantissas.

## Important APIs/data structures
- `boost::math::tools::fmod_workaround(T a, T b)` forwards to `fmod` for generic types.
- A Darwin-specific `long double` specialization calls global `::fmodl`.

## Control flow
The generic function imports standard math names via `BOOST_MATH_STD_USING` and returns `fmod(a,b)`. Preprocessor checks for Apple/Darwin and long-double mantissa width enable the specialization.

## Dependencies
It includes `<math.h>` on Apple-style platforms and Boost.Math config everywhere. It depends on `LDBL_MANT_DIG` or `__LDBL_MANT_DIG__` being available for the specialization guard.

## Integration points
Boost.Math code can call this wrapper instead of `std::fmod` when long-double correctness on Darwin matters.

## Risks
The workaround is narrow and platform-macro dependent; misdetected environments may miss the specialization. Generic forwarding still inherits all normal `fmod` domain behavior. The include guard contains the misspelled token `WORHAROUND`, which is stable internally but easy to mistype if mirrored elsewhere.

## Test/build signals
Tests should include generic float/double/long double results, the Darwin 106-bit long-double case when available, and builds on non-Apple platforms to ensure the specialization is not selected accidentally.
