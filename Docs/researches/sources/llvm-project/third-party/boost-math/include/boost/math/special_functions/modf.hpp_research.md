# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/modf.hpp

## Purpose

This header implements Boost.Math `modf` overloads that split a value into fractional and integral parts while honoring Boost policy behavior through the truncation family.

## Important APIs/Data Structures

- `modf(const T& v, T* ipart, const Policy& pol)` stores `trunc(v, pol)` into `*ipart` and returns `v - *ipart`.
- Overloads exist for `int*`, `long*`, and `long long*` integral output pointers, using `itrunc`, `ltrunc`, and `lltrunc` respectively.
- Policy-free overloads call the corresponding policy-aware overload with `policies::policy<>()`.
- There are no custom data structures.

## Control Flow

Each overload is a direct two-step wrapper: compute the integral part through the appropriate Boost.Math truncation routine, assign it through the pointer argument, then subtract that integral part from the original value to return the fractional part. Default-policy overloads simply forward.

## Dependencies

The header includes Boost.Math config, `trunc.hpp`, and policy declarations. It conditionally includes `math_fwd.hpp` unless `BOOST_MATH_HAS_NVRTC` is defined.

## Integration Points

`math_fwd.hpp` declares matching `modf` overloads and policy macro wrappers for `T*`, `int*`, `long*`, and `long long*` integral outputs. Other Boost.Math code can rely on this header for policy-consistent split behavior rather than using standard `std::modf` directly.

## Risks

The API assumes `ipart` is non-null; there is no defensive null check. Integral-output overloads inherit all range and policy behavior from `itrunc`, `ltrunc`, and `lltrunc`, so large values can raise policy errors or overflow according to truncation rules. The fractional result is computed by subtraction, so signed zero and precision behavior follow the arithmetic type and truncation result.

## Test/Build Signals

Tests should cover positive and negative values, exact integers, signed zero, values outside integer output ranges, and all pointer output types. Build checks should include policy macro wrappers from `math_fwd.hpp` and GPU-annotated compilation where supported.
