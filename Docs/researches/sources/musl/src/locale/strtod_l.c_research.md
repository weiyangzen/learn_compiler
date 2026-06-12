# Research: sources/musl/src/locale/strtod_l.c

## Purpose
This file provides locale-suffixed floating conversion entry points. Musl routes the locale-specific variants to the ordinary strtod/strtof/strtold behavior because numeric conversion is kept compatible with the C/POSIX decimal syntax here.

## Important APIs/data structures
Functions: strtof_l, strtod_l, strtold_l. Macros/constants: _GNU_SOURCE.

## Control flow
The function-level flow maps API selectors or format directives to locale data, applies bounds checks, and returns stable C-locale defaults when musl has no separate table for a category. Key branches cover locale category selection, weak aliases.

## Dependencies
Includes: <stdlib.h>, <locale.h>. Notable external calls/macros visible in the file include strtod, strtof, strtold.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols. Weak aliases present: strtof_l, __strtof_l; strtod_l, __strtod_l; strtold_l, __strtold_l.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
