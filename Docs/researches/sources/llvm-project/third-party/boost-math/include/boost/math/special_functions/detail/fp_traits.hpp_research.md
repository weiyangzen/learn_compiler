# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/fp_traits.hpp

## Purpose
This header selects floating-point classification and bit-access strategies for Boost.Math special functions. It abstracts whether a type should use native `fpclassify` support, numeric-limits based generic handling, or direct IEEE bit masks. It also centralizes platform-dependent `float`, `double`, and `long double` layout knowledge, including endian offsets and extended precision formats.

## Important APIs/Data Structures
The core public detail type is `boost::math::detail::fp_traits<T>`, whose `type` and `sign_change_type` aliases identify the implementation strategy. Tag types include `native_tag`, `generic_tag<has_limits>`, `ieee_copy_all_bits_tag`, and `ieee_copy_leading_bits_tag`. Precision tags are `unknown_precision`, `single_precision`, `double_precision`, and `extended_double_precision`. `fp_traits_non_native<T, Precision>` specializations expose bit masks (`sign`, `exponent`, `flag`, `significand`), a `bits` typedef, and `get_bits`/`set_bits`.

## Control Flow
Preprocessor logic first determines endian configuration, optionally using Boost.Predef or standalone compiler macros. It detects whether standard `fpclassify` should be trusted, then builds type-to-precision mappings via `size_to_precision`. `select_native` prefers `fp_traits_native` for built-in float types only when standard classification is enabled. Otherwise `fp_traits` resolves to platform-specific non-native bit parsing.

## Dependencies
The file depends on `<cstring>`, `<cstdint>`, `<limits>`, `<type_traits>`, `boost/math/tools/config.hpp`, `boost/math/tools/is_standalone.hpp`, and `boost/math/tools/assert.hpp`; non-standalone builds use `boost/predef/other/endian.h`.

## Integration Points
This is infrastructure for classification helpers and special functions that need exact sign, exponent, and significand inspection. It must compile across old compilers, standalone Boost.Math mode, GPU-disabled standard classification paths, and many `long double` ABIs.

## Risks
The highest risk is platform layout mismatch, especially `long double` on uncommon architectures or standalone builds with incomplete endian macros. Bit-copy offsets are architecture-specific and can silently corrupt classification if ABI assumptions drift. Direct `memcpy` bit access is safe for aliasing but assumes representation width and padding match the selected specialization.

## Test/Build Signals
Good signals are compile coverage on little-endian, big-endian, standalone, and C99 `fpclassify` disabled builds. Runtime tests should classify zero, subnormal, normal, infinity, NaN, and sign-bit transformations for `float`, `double`, and available `long double` modes. GPU-support builds should verify that native standard classification is not selected when disallowed.
