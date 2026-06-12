# Research: sources/newlib-cygwin/newlib/libc/stdio/vswscanf.c

## Purpose

`vswscanf.c` implements wide-character scanning from a NUL-terminated wide string using a `va_list`. It adapts the input to the wide scanner with a synthetic `FILE`.

## Important APIs and Data Structures

- `_vswscanf_r(struct _reent *, const wchar_t *, const wchar_t *, va_list)` is the implementation.
- `vswscanf(const wchar_t *, const wchar_t *, va_list)` is the public wrapper.
- The synthetic `FILE f` uses `__SRD | __SSTR`.
- `f._bf._size` and `f._r` are set to `wcslen(str) * sizeof(wchar_t)`.

## Control Flow

The implementation points the stream buffer at the wide input string, sets byte-sized buffer/read counts, assigns `__seofread`, clears ungetc and line-buffer bases, initializes `_ur` and `_flags2`, marks `_file = -1`, and calls `__ssvfwscanf_r()` to scan the memory stream.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `wchar.h`, `string.h`, `stdarg.h`, and `local.h`. It uses `wcslen`, `__seofread`, and `__ssvfwscanf_r`.

## Integration Points

This is the memory-input wrapper for the wide scanner in `vfwscanf.c`. It parallels `vsscanf.c` for narrow strings.

## Risks

The scanner expects byte counts even for wide input, so the `wcslen * sizeof(wchar_t)` calculation is central. Embedded wide NUL characters terminate scanable input. Pushback and refill behavior depend on the synthetic stream fields matching string-only wide scanner assumptions.

## Test and Build Signals

Runtime signals include correct wide string scanning, EOF at input end, wide scanset/string/integer/floating conversions, pushback behavior, and assignment counts. Build signals include linkage to `__ssvfwscanf_r()`.
