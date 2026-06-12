# Research: sources/musl/src/locale/langinfo.c

## Purpose
This file implements nl_langinfo and nl_langinfo_l for musl locale data. It exposes POSIX locale strings such as time names, numeric separators, message yes/no expressions, codeset names, and the musl _NL_LOCALE_NAME extension through locale_t-aware lookup.

## Important APIs/data structures
Tables/arrays: c_time, c_messages, c_numeric.

## Control flow
The function-level flow maps API selectors or format directives to locale data, applies bounds checks, and returns stable C-locale defaults when musl has no separate table for a category. Key branches cover locale category selection, weak aliases, polynomial evaluation.

## Dependencies
Includes: <locale.h>, <langinfo.h>, "locale_impl.h".

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols. Weak aliases present: __nl_langinfo, nl_langinfo; __nl_langinfo_l, nl_langinfo_l.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
