# Research: sources/newlib-cygwin/newlib/libc/stdlib/ecvtbuf.c

## Purpose
`ecvtbuf.c` builds ecvt/fcvt/gcvt-style decimal strings on top of `_dtoa_r` and provides internal helpers used by formatted output.

## Important APIs/Data Structures
Important APIs are `fcvtbuf`, `ecvtbuf`, `_gcvt`, and `_dcvt`. Internal helpers `print_f` and `print_e` format fixed and exponential forms. It uses reentrant conversion buffers `_REENT_CVTBUF` and `_REENT_CVTLEN` when callers pass `NULL`.

## Control Flow
`print_f` and `print_e` call `_dtoa_r`, copy digits, add decimal points, trailing zeros, and exponents as requested. `fcvtbuf` and `ecvtbuf` allocate or reuse conversion buffers, call `_dtoa_r` in modes 3 or 2, copy returned digits, and restore suppressed trailing zeros. `_gcvt` chooses exponential or fixed style based on value magnitude and precision. `_dcvt` dispatches `f`, `g`, and `e` style conversions.

## Dependencies
It depends on `_ansi.h`, `stdlib.h`, `string.h`, `reent.h`, `mprec.h`, `local.h`, `_dtoa_r`, `_realloc_r`, `_mprec_log10`, and optional `_REENT_THREAD_LOCAL` conversion buffer storage.

## Integration Points
`efgcvt.c` exposes public `ecvt`, `fcvt`, and `gcvt` APIs through these helpers. Stdio formatting paths can use `_dcvt` for `printf`-style conversion.

## Risks
Buffer sizing is caller-sensitive for non-NULL buffers and reallocation-sensitive for internal buffers. Special values use `decpt == 9999`. Precision, decimal-point insertion, and trailing-zero restoration are easy to regress.

## Test/Build Signals
Tests should cover `ecvtbuf`, `fcvtbuf`, `_gcvt`, and `_dcvt` for zero, negative values, large/small exponent selection, requested trailing zeros, NaN/Infinity, and NULL-buffer reallocation.
