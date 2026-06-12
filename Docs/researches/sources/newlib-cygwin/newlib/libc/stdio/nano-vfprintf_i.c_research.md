# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfprintf_i.c

## Purpose
Implements nano printf non-floating conversions and common padding/prefix emission.

## Important APIs/Data Structures
Exports `_printf_common` and `_printf_i`. Important state fields are `flags`, `prec`, `dprec`, `width`, `size`, `ret`, `code`, `buf`, and `l_buf` in `struct _prt_data_t`.

## Control Flow
`_printf_i` switches on the conversion code, extracts arguments with `SARG`/`UARG`, builds numbers backward in `buf`, handles signs, alternate prefixes, `%n`, characters, strings, and pointer formatting, then calls `_printf_common`. `_printf_common` computes real field size, emits right padding, sign/prefix, zero padding, and leaves final string emission to the caller pattern.

## Dependencies
Depends on `nano-vfprintf_local.h`, `memchr`, integer types, reentrant `FILE` output callback, and the shared `PRINT`/`PAD` macros.

## Integration Points
Called by the main nano format loop for all non-floating conversions, and shared by the float helper for common padding of floating output.

## Risks
Precision-zero and alternate-octal rules are easy to regress. `%n` writes through caller pointers, pointer width depends on `sizeof(void*)`, and disabled long long support intentionally maps quad handling to long.

## Test/Build Signals
Runtime signals are integer formatting tests for signed/unsigned decimal, octal, hex, `%p`, `%s` precision, `%c`, `%n`, padding, left adjustment, zero padding, and alternate forms.
