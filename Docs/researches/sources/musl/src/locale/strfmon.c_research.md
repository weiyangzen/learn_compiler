# Research: sources/musl/src/locale/strfmon.c

## Purpose
This file implements strfmon and strfmon_l, the monetary formatting functions. It parses conversion flags, width and precision, formats floating monetary values, and emits locale-shaped output while observing buffer limits.

## Important APIs/data structures
Functions: vstrfmon_l, strfmon_l, strfmon.

## Control flow
The function-level flow maps API selectors or format directives to locale data, applies bounds checks, and returns stable C-locale defaults when musl has no separate table for a category. Key branches cover locale category selection.

## Dependencies
Includes: <stdio.h>, <ctype.h>, <stdarg.h>, <monetary.h>, <errno.h>, "locale_impl.h".

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible. Formatting code is buffer-size sensitive and must avoid off-by-one writes while honoring width and precision. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
