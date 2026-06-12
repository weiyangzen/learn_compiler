# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcsnrtombs.c

## Purpose
Implements bounded wide-string to multibyte conversion for `wcsnrtombs`, including locale and reentrant variants.

## Important APIs/Data Structures
Exports `_wcsnrtombs_l`, `_wcsnrtombs_r`, and public `wcsnrtombs`. Uses `mbstate_t`, `_REENT_WCSRTOMBS_STATE`, locale method `loc->wctomb`, and optional thread-local `_tls_wcsrtombs_state`.

## Control Flow
The locale worker uses internal state when `ps` is null, treats null `dst` as unbounded counting, then loops while byte room and wide-character count remain. It converts each wide char to a temporary buffer, copies bytes if they fit, advances `*src` only when writing, sets `*src = NULL` on null terminator, and restores state if the next multibyte sequence would not fit.

## Dependencies
Includes `<reent.h>`, `<newlib.h>`, `<wchar.h>`, `<stdlib.h>`, `<stdio.h>`, `<errno.h>`, `local.h`, and locale support.

## Integration Points
`wcsrtombs.c`, `wcstod.c`, and `wcstold.c` rely on this conversion path. Locale backends provide the actual `wctomb` conversion function.

## Risks
State rollback on insufficient output space is critical for restartable conversion. The reentrant wrapper passes `_REENT` rather than its `r` parameter to `_wcsnrtombs_l`, which is a noteworthy implementation detail.

## Test/Build Signals
Tests should cover null `dst` counting, bounded output truncation with state preservation, null terminator handling, invalid wide characters, `nwc` limits, and locale-dependent multibyte output.
