# Research: sources/newlib-cygwin/newlib/libc/include/limits.h

## Purpose
This header exposes standard integer and system limits for newlib, combining newlib defaults, system limits, and compiler-provided limits.

## Important APIs/data structures
It defines `MB_LEN_MAX`, `NL_ARGMAX`, fallback scalar limits such as `CHAR_BIT`, `SCHAR_MIN/MAX`, `UCHAR_MAX`, `INT_MIN/MAX`, `LONG_MIN/MAX`, C99 long long limits, GNU long long aliases, `_POSIX2_RE_DUP_MAX`, `ARG_MAX`, and `PATH_MAX` when needed.

## Control flow
Compile-time branches use GCC `include_next` when available. For older/non-GCC compilers, the header provides fallback definitions directly.

## Dependencies
It includes `newlib.h`, `sys/cdefs.h`, and `sys/syslimits.h`, plus `sys/config.h` in fallback mode.

## Integration points
Nearly all C code that needs type and path limits includes this header. Iconv's `local.h` uses `MB_LEN_MAX` to size `ICONV_MB_LEN_MAX`.

## Risks
Fallback limits can diverge from compiler or target ABI if configuration macros are wrong. Hard defaults for `ARG_MAX` and `PATH_MAX` may not match every runtime environment.

## Test/build signals
Compile-time static assertions should compare type limits with compiler builtins. Runtime filesystem and exec tests can expose path/argument limit mismatches.
