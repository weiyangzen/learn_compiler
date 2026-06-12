# Research: sources/newlib-cygwin/newlib/libc/stdio/vfwscanf.c

## Purpose

`vfwscanf.c` is the shared wide-character formatted-input engine for `vfwscanf`, `vwscanf`, `vswscanf`, and integer-only wide scanner builds. It parses wide format strings and consumes wide input from `FILE` streams or synthetic string streams.

## Important APIs and Data Structures

- `_vfwscanf_r()`, `vfwscanf()`, and `__svfwscanf_r()` are the full wide scanner entry points.
- `INTEGER_ONLY` remaps symbols to `vfiwscanf`, `_vfiwscanf_r`, and `__svfiwscanf_r`.
- `STRING_ONLY` substitutes `_ungetwc_r`, `__srefill_r`, and `_fgetwc_r` with string-scanning helpers.
- Conversion flags include `LONG`, `LONGDBL`, `SHORT`, `CHAR`, `SUPPRESS`, `POINTER`, `NOSKIP`, and `MALLOC`.
- Conversion classes are `CT_CHAR`, `CT_CCL`, `CT_STRING`, `CT_INT`, and `CT_FLOAT`.
- `INCCL()` tests wide scanset membership.

## Control Flow

The scanner reads the wide format, skips or matches input as scanf rules require, parses conversion specifications, obtains destination pointers from the `va_list`, and reads wide characters from the stream. It uses wide classification and conversion routines for strings, scansets, integers, and floating values. Lookahead is returned with wide pushback. Floating mode uses wide buffers and wide string-to-floating conversion helpers, while integer-only mode excludes those sections.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `newlib.h`, ctype/wctype, stdio, stdlib, stdint, limits, wchar, string, stdarg, errno, and `local.h`. Floating builds also depend on math, float, locale, extended locale data, and `floatio.h`.

## Integration Points

`vwscanf.c` routes stdin scanning here, `vswscanf.c` creates a synthetic wide string stream and calls `__ssvfwscanf_r()`, and `vfiwscanf.c` includes this file for integer-only symbols. `ungetwc.c` supplies compatible pushback for stream scanning.

## Risks

Wide scanners must reconcile wide-character logic with byte-sized `FILE` internals. Match/input failure returns, `%m` allocation, scanset boundaries, and pushback are high-risk areas. Macro builds must keep full and integer-only symbol sets separate.

## Test and Build Signals

Build signals include full wide, integer-only, string-only, positional, long-long, long-double, POSIX extension, and locale configurations. Runtime signals include correct wide assignment counts, EOF behavior, integer and floating parsing, scanset handling, width enforcement, `%m` allocation cleanup, and `vswscanf` memory-input behavior.
