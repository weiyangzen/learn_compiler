# Research: sources/newlib-cygwin/newlib/libc/ctype/wctype.c

## Purpose
This file implements lookup of named wide-character classification classes. It converts standard class names such as `"alpha"`, `"digit"`, and `"space"` into internal `wctype_t` descriptors for later use by wide classification APIs.

## Important APIs/data structures
- `wctype_t _wctype_r(struct _reent *r, const char *c)` is the reentrant lookup implementation.
- `wctype_t wctype(const char *c)` is the public wrapper when `_REENT_ONLY` is not defined.
- `WC_ALNUM`, `WC_ALPHA`, `WC_BLANK`, `WC_CNTRL`, `WC_DIGIT`, `WC_GRAPH`, `WC_LOWER`, `WC_PRINT`, `WC_PUNCT`, `WC_SPACE`, `WC_UPPER`, and `WC_XDIGIT` are the recognized descriptors.
- `_REENT_ERRNO(r)` records `EINVAL` for invalid names.

## Control flow
`_wctype_r` switches on the first byte of the input string to reduce comparisons, then uses `strcmp` to match the complete class name. Recognized names return their descriptor immediately. If no branch matches, it sets `EINVAL` in the reentrancy object and returns `0`. The public `wctype` wrapper delegates to `_wctype_r(_REENT, c)`.

## Dependencies
The file includes `<_ansi.h>`, `<string.h>`, `<reent.h>`, `<wctype.h>`, `<errno.h>`, and `local.h`. It depends on local descriptor constants, string comparison, and newlib's reentrant errno mechanism.

## Integration points
This is the descriptor lookup front end for wide classification functions such as `iswctype` and locale variants. `wctype_l.c` delegates to `wctype`, so both locale-neutral and explicit-locale lookup share the same descriptor namespace. The `_wctype_r` implementation fits newlib's reentrant API pattern.

## Risks
The implementation dereferences `*c` before validation, so callers must provide a valid string pointer. Only the documented class names are supported; nonstandard class names fail with `EINVAL`. Descriptor correctness depends on the constants from `local.h` remaining aligned with downstream classification code.

## Test/build signals
Tests should cover every recognized class name, invalid names, and reentrant `errno` behavior on failure. Build checks should confirm that `_REENT_ONLY` suppresses the public wrapper while keeping `_wctype_r` available.
