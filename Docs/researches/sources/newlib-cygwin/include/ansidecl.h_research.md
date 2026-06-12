# Research: sources/newlib-cygwin/include/ansidecl.h

## Purpose
This header provides compiler-compatibility macros used by GNU code that wants GCC extensions when available but must remain buildable with older or non-GCC compilers. It smooths over inline support, attributes, enum bitfields, exported constants, constexpr, and noncopyable C++ class declarations.

## Important APIs/Data Structures
The main version macro is `GCC_VERSION`, computed from `__GNUC__` and `__GNUC_MINOR__`. Attribute wrappers include `ATTRIBUTE_MALLOC`, `ATTRIBUTE_UNUSED`, `ATTRIBUTE_NORETURN`, `ATTRIBUTE_NONNULL`, `ATTRIBUTE_RETURNS_NONNULL`, `ATTRIBUTE_PURE`, `ATTRIBUTE_PRINTF`, `ATTRIBUTE_FPTR_PRINTF`, `ATTRIBUTE_NULL_PRINTF`, `ATTRIBUTE_SENTINEL`, `ATTRIBUTE_ALIGNED_ALIGNOF`, `ATTRIBUTE_PACKED`, `ATTRIBUTE_COLD`, `ATTRIBUTE_HOT`, `ATTRIBUTE_NO_SANITIZE_UNDEFINED`, `ATTRIBUTE_NONSTRING`, `ATTRIBUTE_RESULT_SIZE_1`, `ATTRIBUTE_RESULT_SIZE_2`, `ATTRIBUTE_RESULT_SIZE_1_2`, and `ATTRIBUTE_WARN_UNUSED_RESULT`. Other important macros are `ARG_UNUSED`, `EXPORTED_CONST`, `ENUM_BITFIELD`, `CONSTEXPR`, and `DISABLE_COPY_AND_ASSIGN`.

## Control Flow
All behavior is preprocessor controlled. The header first normalizes `inline` for C89 and old GCC, disables `__attribute__` on unsupported compilers, then conditionally defines each wrapper according to GCC version and C++ mode. C++ support is guarded with `extern "C"` and C++11-specific deletion syntax where available.

## Dependencies
It depends on compiler predefined macros including `__GNUC__`, `__GNUC_MINOR__`, `__cplusplus`, `__STDC_VERSION__`, `__SUNPRO_C`, `__C99FEATURES__`, and `__cpp_constexpr`. It does not include other project headers.

## Integration Points
This is a foundational include for code shared across GNU toolchain components. Call sites use the wrappers in function prototypes, function pointer types, structure declarations, labels, and classes without directly testing compiler versions.

## Risks
Because these macros affect declarations globally, an incorrect compatibility definition can create ABI or diagnostic differences across many files. Undefining `inline` is invasive but intentional; include ordering matters if another header already relies on a different inline definition. Attribute availability is approximate for GCC-compatible compilers that define `__GNUC__` but diverge semantically.

## Test/Build Signals
The key signal is broad compilation across C89, C99, C++, and GCC-version compatibility modes. Warning-sensitive builds should verify that format checking, unused annotations, noreturn, packed layout, and alloc-size annotations are accepted or elided as expected.
