# Research: sources/newlib-cygwin/winsup/cygwin/include/limits.h

## Purpose
Builds the public Cygwin limits header, combining ISO C scalar limits, POSIX visibility-dependent limits, and `cygwin/limits.h` runtime bounds.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `CHAR_BIT`, `LONG_BIT`, `WORD_BIT`, `MB_LEN_MAX`, `SCHAR_MIN`, `SCHAR_MAX`, `SCHAR_WIDTH`, `UCHAR_MAX`, `UCHAR_WIDTH`, `CHAR_MIN`, `CHAR_MAX`, `CHAR_WIDTH`, `SHRT_MIN`, `SHRT_MAX`, `SHRT_WIDTH`, `USHRT_MAX`, `USHRT_WIDTH`, `__INT_MAX__`, and 70 more. The header role is public C/POSIX compatibility include, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_LIMITS_H___` guard; then imports `features.h`, `bits/wordsize.h`, `cygwin/limits.h` before exposing local declarations; conditional blocks gate declarations on `_LIMITS_H___`, `_MACH_MACHLIMITS_H_`, `__XSI_VISIBLE || __POSIX_VISIBLE >= 200809`, `MB_LEN_MAX`, `defined(__STDC_WANT_IEC_60559_BFP_EXT__) || __ISO_C_VISIBLE >= 2023`, and 10 more; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `features.h`, `bits/wordsize.h`, `cygwin/limits.h`.

## Integration Points
Integrates at compile time by supplying constants, typedefs, and layout definitions consumed by adjacent public headers and application source.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
