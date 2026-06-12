# Research: sources/newlib-cygwin/newlib/libc/machine/msp430/tiny-printf.c

## Purpose

`tiny-printf.c` implements MSP430 tiny formatted output by adapting nano `vfprintf` logic to write directly to file descriptor 1.

## Important APIs and Data Structures

Important APIs include `__tiny__sfputs_r`, `__tiny_vfprintf_r`, and the public tiny printf wrapper at the end of the file. It uses `struct _prt_data_t`, `va_list`, nano formatting helpers `_printf_i` and optionally `_printf_float`, plus the `PRINT` and `GET_ARG` support macros from included nano headers.

## Control Flow

`__tiny__sfputs_r` bypasses stdio buffering and calls `write(1, buf, len)`. `__tiny_vfprintf_r` scans literal text and conversion sequences, parses flags, width, precision, length modifiers, and conversion codes, then delegates integer or floating formatting to nano helpers and sends output through the tiny put function.

## Dependencies

It depends on many newlib internal headers: `<reent.h>`, `<stdio.h>`, `<newlib.h>`, `../../stdio/local.h`, `../../stdlib/local.h`, `../../stdio/fvwrite.h`, and `../../stdio/nano-vfprintf_local.h`, as well as a working `write` backend.

## Integration Points

The MSP430 `Makefile.inc` includes this file only for `NEWLIB_NANO_FORMATTED_IO`, where code size is more important than full stream behavior.

## Risks

The file deliberately removes normal stream and reentrancy behavior, so callers expecting arbitrary `FILE *` destinations, locking, or buffering will not get it. Format parser changes must stay compatible with nano helper expectations.

## Test and Build Signals

Build signals are successful MSP430 nano formatted-I/O builds with the required nano support objects. Runtime signals include correct output for literals, flags, width, precision, integer conversions, optional float conversions, and error propagation from `write`/`__sferror`.
