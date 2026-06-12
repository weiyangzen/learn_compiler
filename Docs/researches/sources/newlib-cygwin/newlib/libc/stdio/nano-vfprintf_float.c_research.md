# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfprintf_float.c

## Purpose
Implements optional floating-point conversions for nano printf.

## Important APIs/Data Structures
Exports weak `_printf_float` plus helpers `__cvt` and `__exponent`. Uses `_PRINTF_FLOAT_TYPE`, `_DTOA_R`, `FREXP`, `MAXEXPLEN`, `DEFPREC`, and float-related fields in `struct _prt_data_t`.

## Control Flow
The helper detects NaN/Inf and signs, selects conversion behavior for `%e`, `%f`, `%g`, and related cases, calls `_DTOA_R` to produce digits, builds decimal/exponent text, then delegates common padding and prefix handling through `_printf_common` and output callbacks.

## Dependencies
Depends on math functions/macros (`isnan`, `isinf`, `signbit`, `frexp`), locale decimal point lookup, dtoa support, and `nano-vfprintf_local.h`.

## Integration Points
Linked only when floating printf support is needed through the weak `_printf_float` symbol. The main nano formatter dispatches here for floating conversion codes.

## Risks
Locale decimal points, exponent formatting, dtoa ownership, and precision edge cases can change observable printf results. Weak linkage means accidental strong references increase nano image size.

## Test/Build Signals
Build signals include configurations with `NO_FLOATING_POINT` and with float enabled. Runtime signals include `%f`, `%e`, `%g`, uppercase variants, precision, signs, NaN/Inf, and locale decimal point behavior.
