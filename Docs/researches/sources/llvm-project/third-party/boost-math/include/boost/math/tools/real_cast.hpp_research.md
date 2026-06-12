# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/real_cast.hpp

## Purpose
This header centralizes a small `real_cast` helper for converting between numeric real types while carrying Boost.Math's conditional `noexcept` policy for floating-point conversions.

## Important APIs/data structures
- `boost::math::tools::real_cast<To>(T t)` returns `static_cast<To>(t)`.
- The function is `constexpr` and conditionally `noexcept` when both source and destination satisfy `BOOST_MATH_IS_FLOAT`.

## Control flow
There is no branching. The function directly casts the input value to the requested destination type.

## Dependencies
It includes `boost/math/tools/config.hpp` for `BOOST_MATH_IS_FLOAT` and Boost.Math portability macros.

## Integration points
This is a lightweight adapter for code that wants a uniform cast operation with the same exception specification style as other Boost.Math tools. It lives in `boost::math::tools`.

## Risks
All semantic risk is inherited from `static_cast`: narrowing, precision loss, overflow, or user-defined conversion behavior are not checked. The conditional `noexcept` only models the macro's view of floating-point types and may not capture throwing user-defined conversions.

## Test/build signals
Compile-time tests should cover `constexpr` use, built-in floating conversions, user-defined numeric types, and exception specification checks. Build impact is minimal because the header has only one Boost.Math dependency.
