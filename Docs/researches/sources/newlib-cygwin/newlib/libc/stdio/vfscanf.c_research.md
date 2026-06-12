# Research: sources/newlib-cygwin/newlib/libc/stdio/vfscanf.c

## Purpose

`vfscanf.c` is the shared narrow formatted-input engine for `vfscanf`, `vscanf`, `vsscanf`, and integer-only scanner variants. It parses scanf format strings, consumes input from a `FILE`, converts fields, and stores results through pointers from a `va_list`.

## Important APIs and Data Structures

- `_vfscanf_r()`, `vfscanf()`, and `__svfscanf_r()` are the full scanner entry points in stream builds.
- `INTEGER_ONLY` remaps names to `vfiscanf`, `_vfiscanf_r`, and `__svfiscanf_r`.
- `STRING_ONLY` replaces locking/refill/pushback with string-specific helpers.
- Conversion flags include `LONG`, `LONGDBL`, `SHORT`, `CHAR`, `SUPPRESS`, `POINTER`, `NOSKIP`, and `MALLOC`.
- Conversion classes are `CT_CHAR`, `CT_CCL`, `CT_STRING`, `CT_INT`, and `CT_FLOAT`.
- POSIX `%m` support tracks allocated destination pointers with the local `m_ptrs` structure.

## Control Flow

Stream entries initialize stdio and delegate to `__SVFSCANF_R()`. String-only integer builds provide `_sungetc_r()`, `__ssrefill_r()`, and `_sfread_r()` to scan memory streams without full file I/O. The main scanner loops over the format string, matches whitespace and literals, parses conversion specifications, applies field width and length modifiers, reads from `fp`, and stores converted values unless assignment is suppressed. Integer conversions collect a token and call reentrant strto* helpers; floating conversions collect decimal/hex-like tokens, adjust exponents for long runs of zeros, and use `_strtod_r()` or `_strtold_r()`. On input failure it returns `EOF` only if no assignments succeeded, and always unlocks the stream before returning.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `newlib.h`, ctype/wctype, stdio, stdlib, stdint, limits, wchar, string, stdarg, errno, `local.h`, and `../stdlib/local.h`. Floating builds depend on math, float, locale, and `floatio.h`.

## Integration Points

`vscanf.c`, `vsscanf.c`, `viscanf.c`, `vsiscanf.c`, and `vfiscanf.c` route into the scanner symbols produced here. It also depends on `ungetc.c`-compatible pushback behavior for lookahead.

## Risks

Scanf semantics are sensitive to distinguishing input failure from match failure. `%m` allocation must be freed on EOF paths. Width limits, multibyte handling, positional arguments, and pushback must preserve exactly consumed character counts. Integer-only macro builds must not accidentally depend on floating conversion.

## Test and Build Signals

Build signals include full, integer-only, string-only, positional, long-long, long-double, and POSIX extension configurations. Runtime signals include correct assignment counts, EOF returns, `%m` cleanup, scansets, numeric base detection, float parsing, width enforcement, pushback after failed matches, and `vsscanf` memory-input behavior.
