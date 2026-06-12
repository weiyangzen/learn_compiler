# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/is_detected.hpp

## Purpose

This header implements the C++ detection idiom for Boost.Math without requiring newer standard library facilities.

## Important APIs and Data Structures

- `void_t<T...>` aliases `void`.
- `detail::detector<Default, AlwaysVoid, Op, Args...>` selects detection success or failure.
- `nonesuch` is an unconstructible sentinel type.
- Public aliases: `is_detected`, `detected_t`, and `detected_or`.

## Control Flow

Template substitution drives the logic. The primary `detector` reports failure with `false_type` and `Default`. The partial specialization activates when `Op<Args...>` is well formed, reporting `true_type` and exposing the detected type.

## Dependencies

The header includes `boost/math/tools/type_traits.hpp` for Boost.Math's type-trait aliases and integral constants.

## Integration Points

Other Boost.Math headers can use these aliases to conditionally enable code based on the presence of nested types, member functions, operators, or expression forms.

## Risks

Detection only answers whether a substitution is well formed; it does not validate semantics, noexcept behavior, or runtime costs. Mis-specified `Op` aliases can produce hard errors outside the intended substitution context.

## Test and Build Signals

Tests should cover successful and failed expression detection, `detected_t` result extraction, default fallback through `detected_or`, and use with incomplete or nonconstructible types.
