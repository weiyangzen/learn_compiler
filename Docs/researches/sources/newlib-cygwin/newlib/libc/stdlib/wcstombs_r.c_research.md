# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstombs_r.c

## Purpose
Implements the reentrant worker for non-restartable wide-string to multibyte conversion.

## Important APIs/Data Structures
Exports `_wcstombs_r(struct _reent *, char *, const wchar_t *, size_t, mbstate_t *)`. Uses temporary byte buffer `buff[8]`, caller-supplied `mbstate_t`, and `__WCTOMB`.

## Control Flow
If destination is null, it converts the entire wide string to count bytes and returns the count excluding the terminating null. Otherwise it loops while output space remains, converts each wide char, copies as many bytes as fit, returns when the null wide char is seen, or returns the original limit when truncated.

## Dependencies
Includes `<stdlib.h>`, `<wchar.h>`, and `local.h`. Uses `__WCTOMB`.

## Integration Points
Called by `wcstombs.c` and provides an older API shape distinct from restartable `wcsrtombs`.

## Risks
Partial copying of a multibyte sequence can occur when `n < bytes`, because it copies `num_to_copy` and returns `max`; callers must interpret truncation carefully. Invalid character errors return `(size_t)-1`.

## Test/Build Signals
Tests should cover null destination counts, exact-fit null terminator, truncation in the middle of multibyte output, invalid conversion, and state behavior.
