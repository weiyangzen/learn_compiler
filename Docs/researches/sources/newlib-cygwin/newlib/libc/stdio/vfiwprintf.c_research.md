# Research: sources/newlib-cygwin/newlib/libc/stdio/vfiwprintf.c

## Purpose

`vfiwprintf.c` builds the integer-only wide-character formatted output engine. It defines `INTEGER_ONLY` and includes `vfwprintf.c` to emit wide `iprintf`-style symbols.

## Important APIs and Data Structures

- `INTEGER_ONLY` selects `VFWPRINTF` as `vfiwprintf` and `_VFWPRINTF_R` as `_vfiwprintf_r`.
- The included implementation uses wide format strings, wide output buffers, `wchar_t` conversion buffers, and the same integer formatting flag model as `vfprintf.c`.
- String-only variants can emit `_svfiwprintf_r`.

## Control Flow

There is no direct function body in this file. Preprocessing maps the generic wide formatter in `vfwprintf.c` to integer-only names and suppresses floating-point conversion setup. Runtime behavior remains the wide formatter's loop over literal wide text and `%` conversions, including width, precision, padding, signed/unsigned integer conversion, and stream flushing.

## Dependencies

The direct dependency is `vfwprintf.c`. That included file depends on newlib stdio internals, `wchar.h`, reentrancy, `fvwrite.h`, `vfieeefp.h`, locale configuration, and file-locking helpers.

## Integration Points

This object is the wide counterpart to `vfiprintf.c`, providing integer-only wide formatted output for callers that want to avoid floating-point formatter cost.

## Risks

The build relies on include-time macro specialization, so symbol mapping and conditional floating sections must remain clean. Wide output also depends on byte-size accounting in `FILE` buffers even though the logical output unit is `wchar_t`.

## Test and Build Signals

Build signals include no duplicate symbols with `vfwprintf.o` and no unresolved floating helpers in integer-only configurations. Runtime signals include correct wide literal output, `%d`/`%u`/`%x` conversions, padding, precision, and error propagation from the underlying wide stream.
