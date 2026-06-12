# Research: sources/musl/src/locale/localeconv.c

## Purpose
This file implements localeconv by returning the process locale numeric and monetary formatting description. In musl this is intentionally minimal, mostly C-locale values, with per-thread locale-aware numeric decimal point handling.

## Important APIs/data structures
Data structures referenced or defined: struct lconv.

## Control flow
The function-level flow maps API selectors or format directives to locale data, applies bounds checks, and returns stable C-locale defaults when musl has no separate table for a category. Key branches cover locale category selection.

## Dependencies
Includes: <locale.h>, <limits.h>.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
