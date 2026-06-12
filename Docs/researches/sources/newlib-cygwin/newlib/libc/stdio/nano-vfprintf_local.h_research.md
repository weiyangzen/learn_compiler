# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfprintf_local.h

## Purpose
Defines the compact nano printf private contract: flags, conversion state, output macros, argument extraction, and formatter helper prototypes.

## Important APIs/Data Structures
Important data structures are `struct _prt_data_t`, `quad_t`/`u_quad_t` aliases, `BUF`, sign/prefix buffer `l_buf`, conversion flags such as `ALT`, `LADJUST`, `ZEROPAD`, `LONGINT`, `SHORTINT`, `HEXPREFIX`, and helper prototypes `_printf_common`, `_printf_i`, and weak `_printf_float`.

## Control Flow
This header controls compile-time features by disabling positional arguments, long double, long long, and C99 format extensions for nano builds. Runtime helpers use `PRINT`, `PAD`, and `PRINTANDPAD`, which call a supplied output function and jump to `error` on failure.

## Dependencies
Depends on locale and math support when floating point is enabled, `_dtoa_r` for float conversion, and `va_arg` for argument extraction. It assumes callers provide `struct _reent`, `FILE`, and the output callback signature.

## Integration Points
Shared by `nano-vfprintf.c`, `nano-vfprintf_i.c`, and `nano-vfprintf_float.c`; it keeps integer and optional floating formatting linked through one `struct _prt_data_t`.

## Risks
The error-handling macros contain `goto error`, so they only work in functions with the expected label. Weak `_printf_float` allows size savings, but callers must handle it being absent. Disabled long long/long double support intentionally changes full printf semantics.

## Test/Build Signals
Build signals include nano printf with and without `NO_FLOATING_POINT`. Runtime signals include padding, precision, sign/prefix, and weak float-link behavior.
