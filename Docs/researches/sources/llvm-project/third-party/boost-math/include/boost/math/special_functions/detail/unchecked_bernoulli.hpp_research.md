# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/unchecked_bernoulli.hpp

## Purpose

`unchecked_bernoulli.hpp` provides header-only lookup helpers for even Bernoulli numbers `B_2n` without range or policy error checking. It is a low-level Boost.Math detail header used by higher-level special-function code that already knows the requested Bernoulli index is valid for the selected numeric type.

## Important APIs/Data Structures

- `max_bernoulli_b2n<T>` exposes the largest supported `n` for `unchecked_bernoulli_b2n<T>(n)`.
- `detail::bernoulli_imp_variant<T>` selects the storage strategy from the target type's exponent range, radix, precision, and convertibility.
- `detail::unchecked_bernoulli_data<T, Variant>` owns the precomputed Bernoulli tables for each variant.
- `detail::unchecked_bernoulli_imp<T>(n, tag)` dispatches to the selected table representation.
- `unchecked_bernoulli_b2n<T>(n)` is the public unchecked accessor returning `B_2n` as `T`.

## Control Flow

`unchecked_bernoulli_b2n<T>()` computes a compile-time tag from `bernoulli_imp_variant<T>` and forwards to `detail::unchecked_bernoulli_imp`. Variant `0` stores small Bernoulli values as signed integer numerator and denominator arrays, then divides them as `T`. Variants `1`, `2`, and `3` use precomputed `float`, `double`, and `long double` arrays sized by `max_bernoulli_b2n<T>`. Variant `4` handles uncommon multiprecision types that cannot convert from `std::int64_t` by using smaller `std::int32_t` numerator and denominator tables.

The table definitions are duplicated across `BOOST_MATH_HAVE_CONSTEXPR_TABLES` branches: constexpr static members are used when supported, otherwise out-of-class static const definitions are emitted. The function itself performs no bounds checks; the caller must keep `n <= max_bernoulli_b2n<T>::value`.

## Dependencies

The header depends on standard `<array>`, `<limits>`, `<type_traits>`, `<cmath>`, and fixed-width integer types. Boost dependencies include policy error-handling declarations, constants, and `math_fwd.hpp`. Configuration macros such as `BOOST_MATH_HAVE_CONSTEXPR_TABLES` and `BOOST_MATH_CONSTEXPR_TABLE_FUNCTION` control whether tables can participate in constexpr evaluation.

## Integration Points

The exported `unchecked_bernoulli_b2n` supports other Boost.Math special functions that need Bernoulli numbers in series expansions. In this subset, `digamma.hpp` uses the checked Bernoulli interface in its generic high-precision asymptotic series; this unchecked table header is the underlying fast data source for such Bernoulli-number access paths elsewhere in Boost.Math.

## Risks

The accessor is explicitly unchecked, so an out-of-range `n` indexes past the selected table. Precision and range depend on the detected variant, so unusual arithmetic types may fall back to shorter rational tables or generic handling. The long double table is very large and contains huge constants, making compiler support for long-double literals and pedantic warning behavior relevant. Any change to `max_bernoulli_index` values must stay synchronized with the corresponding table lengths.

## Test/Build Signals

Build signals include successful compilation with and without `BOOST_MATH_HAVE_CONSTEXPR_TABLES`, across `float`, `double`, `long double`, and multiprecision-like `T` variants. Functional signals are exact or close agreement for known values such as `B_0`, `B_2`, `B_4`, and larger in-range `B_2n`, plus boundary checks in callers that avoid requesting values above `max_bernoulli_b2n<T>::value`.
