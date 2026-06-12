# Research: sources/newlib-cygwin/newlib/libc/stdio/vfwprintf.c

## Purpose

`vfwprintf.c` is the shared wide-character formatted-output engine. It implements `vfwprintf`-style stream output and, under macro selection, string and integer-only wide-output variants.

## Important APIs and Data Structures

- `_vfwprintf_r()`/`vfwprintf()` are emitted in full stream builds; `_svfwprintf_r()` is used by wide string wrappers.
- `INTEGER_ONLY` maps the same implementation to `vfiwprintf` and `_vfiwprintf_r`.
- `__sbwprintf()` optimizes unbuffered wide output through a temporary byte buffer when enabled.
- Wide output helpers are selected as `__swprint_r`, `__sswprint_r`, `__sfputws_r`, or `__ssputws_r`.
- `union arg_val` and `get_arg()` support positional arguments.
- Format flags mirror narrow `vfprintf.c`, while buffers and literals use `wchar_t`.

## Control Flow

The implementation initializes and locks real streams, checks orientation for wide output, and verifies write capability. It then scans a wide format string, emits literal spans, parses flags/width/precision/length modifiers, extracts arguments, converts them to wide text, pads and prefixes fields, and flushes output batches. Floating conversions use `wcvt()` and `wexponent()` when enabled, with `vfieeefp.h` providing floating layout details.

## Dependencies

The file depends on `newlib.h`, `_ansi.h`, reentrancy, stdio, stdlib, string, limits, stdint, wchar, locks, stdarg, `local.h`, `fvwrite.h`, and `vfieeefp.h`. Locale support is included for floating/C99-format behavior and extended locale configurations.

## Integration Points

`vwprintf.c` calls `_vfwprintf_r()` for stdout. `vswprintf.c` builds a synthetic wide string stream and calls `_svfwprintf_r()`. `vfiwprintf.c` includes this file with `INTEGER_ONLY`.

## Risks

Wide output still uses byte-oriented `FILE` buffer fields, so byte counts and wide-character counts must stay aligned. Floating, locale, and positional paths are shared with many macro configurations. The function must NUL-terminate only where string wrappers handle it; the engine itself writes formatted content.

## Test and Build Signals

Build signals include full wide, string-only wide, integer-only wide, long-long, long-double, C99, locale, and unbuffered optimization configurations. Runtime signals include correct wide literals, integer and floating conversions, width/precision, padding, orientation enforcement, stream errors, and `vswprintf` integration.
