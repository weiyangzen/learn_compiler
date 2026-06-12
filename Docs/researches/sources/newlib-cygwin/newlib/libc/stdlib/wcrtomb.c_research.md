# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcrtomb.c

## Purpose
Implements `wcrtomb` and `_wcrtomb_r`, converting one wide character to a multibyte sequence with optional conversion state.

## Important APIs/Data Structures
Exports `_wcrtomb_r(struct _reent *, char *, wchar_t, mbstate_t *)` and public `wcrtomb`. Uses `mbstate_t`, `_REENT_WCRTOMB_STATE`, and optional thread-local `_tls_wcrtomb_state`.

## Control Flow
If multibyte support is enabled and `ps` is null, the function uses reentrant internal state. If `s` is null it converts `L'\0'` into a local buffer to reset/query state; otherwise it converts `wc` into `s`. Conversion failure resets `ps->__count`, sets `EILSEQ`, and returns `(size_t)-1`.

## Dependencies
Includes `<reent.h>`, `<newlib.h>`, `<wchar.h>`, `<stdlib.h>`, `<stdio.h>`, `<errno.h>`, and `local.h`. Uses `__WCTOMB`.

## Integration Points
Used by higher-level wide-to-multibyte APIs and locale conversion backends. The public fast path duplicates reentrant logic unless size optimization requests delegation.

## Risks
When `_MB_CAPABLE` is not enabled, null `ps` handling differs because internal state setup is conditional. State reset on error must match multibyte backend expectations.

## Test/Build Signals
Tests should cover ASCII, stateful encodings if available, null `s`, null `ps`, invalid wide characters, and `PREFER_SIZE_OVER_SPEED` builds.
