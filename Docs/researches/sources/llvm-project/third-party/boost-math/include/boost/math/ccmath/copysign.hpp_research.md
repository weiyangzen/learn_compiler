# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/copysign.hpp

## Purpose
This header provides constexpr-capable `copysign`, `copysignf`, and `copysignl`.

## Important APIs/Data Structures
The core helper is `detail::copysign_impl<T>(mag, sgn)`, with same-type and mixed-type public overloads. Mixed arguments use Boost.Math promotion traits.

## Control Flow
During constant evaluation, the implementation takes the absolute value of `mag` and negates it when `signbit(sgn)` is true. Runtime calls delegate to `std::copysign`. Float and long-double wrappers call the templated API.

## Dependencies
It depends on `<cmath>`, `<cstdint>`, `<limits>`, type traits, `BOOST_MATH_IS_CONSTANT_EVALUATED`, Boost.Math promotion/config, and local `abs.hpp` and `signbit.hpp`.

## Integration Points
It is included by the umbrella `ccmath.hpp` and is useful for constexpr implementations that need to preserve sign semantics independently of magnitude.

## Risks
Correct signed-zero behavior depends on `signbit`. Mixed-type promotion can differ from direct standard overload resolution. NaN payload/sign preservation is only as strong as the local absolute-value/signbit logic.

## Test/Build Signals
Signals include constexpr checks for positive/negative signs, signed zero, NaN sign inputs, mixed numeric types, and runtime parity with `std::copysign`.
