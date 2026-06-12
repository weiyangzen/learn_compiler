# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/promotion.hpp

## Purpose

This header defines Boost.Math argument-promotion traits that select a common computation type for math function wrappers, especially when mixing integer and floating-point arguments.

## Important APIs and Data Structures

- `promote_arg<T>` promotes integral `T` to `double`; otherwise it leaves `T`.
- `pa2_integral_already_removed<T1, T2>` chooses a combined type for two already-promoted arguments.
- `promote_args_permissive<Args...>` and alias `promote_args_permissive_t`.
- `promote_args<Args...>` and alias `promote_args_t`, with optional long-double static assertion.

## Control Flow

Single-argument promotion removes cv-qualification and maps integers to `double`. Variadic promotion recursively promotes the head and tail, then combines two promoted types. If both are floating point, it uses a common type including `float`; otherwise it applies an asymmetric convertibility rule.

## Dependencies

The header includes Boost.Math config and type traits. It relies on Boost.Math aliases such as `conditional`, `common_type_t`, `remove_cv`, and floating/integral type traits.

## Integration Points

Boost.Math special functions use these traits to forward mixed arguments to a single real computation type, reducing duplicate instantiations and matching C-style math promotion expectations.

## Risks

Promotion choices affect overload resolution, precision, and ABI. Integer inputs always become `double`, so all-float behavior requires explicit float arguments. Platforms defining `BOOST_MATH_NO_LONG_DOUBLE_MATH_FUNCTIONS` reject promoted long double types.

## Test and Build Signals

Compile-time tests should assert promoted types for integer-only, integer/float, float/double, double/long double, and user-defined convertible types. Build signals include the long-double guard on platforms without long-double math support.
