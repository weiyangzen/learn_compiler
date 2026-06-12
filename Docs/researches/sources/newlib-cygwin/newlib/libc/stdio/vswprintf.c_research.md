# Research: sources/newlib-cygwin/newlib/libc/stdio/vswprintf.c

## Purpose

`vswprintf.c` implements bounded wide-character string formatting for `va_list` callers. It formats into a caller-provided `wchar_t` buffer and enforces POSIX-style overflow failure when output does not fit.

## Important APIs and Data Structures

- `_vswprintf_r(struct _reent *, wchar_t *, size_t, const wchar_t *, va_list)` is the implementation.
- `vswprintf(wchar_t *, size_t, const wchar_t *, va_list)` is the public wrapper.
- A synthetic `FILE f` is configured as `__SWR | __SSTR`.
- Buffer capacity is tracked in bytes: `(size - 1) * sizeof(wchar_t)`.

## Control Flow

The function rejects sizes that would overflow `FILE` byte counts with `EOVERFLOW`. It initializes a wide string stream over `str`, calls `_svfwprintf_r()`, then writes a wide NUL terminator whenever `size > 0`. If the formatter reports that it would have printed at least `size` wide characters, this wrapper sets `EOVERFLOW` and returns `-1` rather than returning the needed size.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `wchar.h`, `limits.h`, `stdarg.h`, `errno.h`, and `local.h`. It calls `_svfwprintf_r()` and `_REENT_ERRNO`.

## Integration Points

This is the wide string-output wrapper around the engine in `vfwprintf.c`. `vwprintf.c` handles stdout, while this file handles caller-supplied memory.

## Risks

Byte-vs-wide-character accounting is the key risk. Unlike `vsnprintf`, overflow returns `-1`, so shared assumptions between narrow and wide wrappers can be wrong. The code relies on `_svfwprintf_r()` not writing the terminator itself.

## Test and Build Signals

Runtime signals include correct wide output, NUL termination, `EOVERFLOW` for too-small buffers and excessive sizes, and return values below `size` on success. Build signals include linkage to `_svfwprintf_r()` and `_REENT_ONLY` wrapper control.
