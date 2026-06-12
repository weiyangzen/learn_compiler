# Research: sources/valgrind/coregrind/m_demangle/ansidecl.h

## Purpose

`ansidecl.h` is a compiler-compatibility header used by the demangling code. It normalizes access to GCC and C/C++ language extensions so shared C and C++ code can use attribute, inline, enum bitfield, constexpr, and copy-control macros without scattering compiler-version conditionals through implementation files.

## Important APIs/Data Structures

- `_ANSIDECL_H` is the include guard, and the declarations are wrapped in `extern "C"` when included from C++.
- `GCC_VERSION` encodes `__GNUC__` and `__GNUC_MINOR__` as `major * 1000 + minor`, allowing preprocessor checks against numeric thresholds.
- `inline` is normalized for C89, C99, C++, GCC, and SunPro C feature modes.
- `__attribute__(x)` is defined away for compilers older than GCC 2.7.
- Attribute wrappers include `ATTRIBUTE_MALLOC`, `ATTRIBUTE_UNUSED_LABEL`, `ATTRIBUTE_UNUSED`, `ARG_UNUSED`, `ATTRIBUTE_NORETURN`, `ATTRIBUTE_NONNULL`, `ATTRIBUTE_RETURNS_NONNULL`, `ATTRIBUTE_PURE`, `ATTRIBUTE_PRINTF`, `ATTRIBUTE_FPTR_PRINTF`, `ATTRIBUTE_NULL_PRINTF`, `ATTRIBUTE_SENTINEL`, `ATTRIBUTE_ALIGNED_ALIGNOF`, `ATTRIBUTE_PACKED`, `ATTRIBUTE_COLD`, `ATTRIBUTE_HOT`, `ATTRIBUTE_NO_SANITIZE_UNDEFINED`, `ATTRIBUTE_NONSTRING`, `ATTRIBUTE_RESULT_SIZE_1`, `ATTRIBUTE_RESULT_SIZE_2`, `ATTRIBUTE_RESULT_SIZE_1_2`, and `ATTRIBUTE_WARN_UNUSED_RESULT`.
- Utility macros include `EXPORTED_CONST`, `ENUM_BITFIELD(TYPE)`, `CONSTEXPR`, and `DISABLE_COPY_AND_ASSIGN(TYPE)`.

## Control Flow

This header is entirely preprocessor-driven. It first establishes `GCC_VERSION`, then conditionally defines language keywords and compatibility fallbacks. Each attribute macro is guarded with `#ifndef` so build systems or earlier headers can override definitions. Version gates enable attributes only when the compiler version is known to parse them. Later sections handle non-attribute portability concerns: `__extension__` for older GCC, C versus C++ const linkage via `EXPORTED_CONST`, enum bitfield representation, C++11 `constexpr`, and C++11 deleted copy operations versus C++03 private declarations.

## Dependencies

The header depends only on compiler predefined macros such as `__GNUC__`, `__GNUC_MINOR__`, `__cplusplus`, `__STDC_VERSION__`, `__SUNPRO_C`, `__C99FEATURES__`, and `__cpp_constexpr`. It does not include other project headers and defines no runtime data structures or functions.

## Integration Points

Demangler sources include this header to write portable declarations with GCC-style diagnostics and optimization attributes. The `ATTRIBUTE_PRINTF*` and `ATTRIBUTE_FPTR_PRINTF*` macros integrate with format-string checking, allocation annotations integrate with compiler static analysis, and `DISABLE_COPY_AND_ASSIGN` supports C++ classes compiled in either modern or older language modes. Because macros are guarded, the header can coexist with build-system-provided compatibility definitions.

## Risks

`GCC_VERSION` assumes `__GNUC__` and `__GNUC_MINOR__` exist when it is not pre-defined; truly non-GCC compilers must either define compatible macros or provide `GCC_VERSION` before inclusion. Defining `__attribute__` and `inline` as macros can affect later headers if inclusion order is not controlled. Attribute version thresholds are conservative but still tied to GCC behavior, so compilers that emulate GCC macros imperfectly may accept or reject different syntax. `DISABLE_COPY_AND_ASSIGN` only creates link-time protection in pre-C++11 mode unless placed under a private access specifier as documented.

## Test/Build Signals

The primary signal is successful preprocessing and compilation of demangler sources under the intended C and C++ modes. Useful checks include compiling with old-GCC compatibility values, modern GCC/Clang-compatible macros, C99 and C++ modes, and C++11 or later to confirm `CONSTEXPR` and deleted copy operations expand correctly. Warning-focused builds should confirm that printf annotations, unused annotations, nonnull annotations, and allocation-size annotations do not produce unsupported-attribute diagnostics on targeted compilers.
