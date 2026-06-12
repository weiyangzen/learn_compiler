# Research: sources/musl/src/locale/legacychars.h

## Purpose
This header is a compiled lookup table used by musl locale/charset code. It contributes static conversion data rather than executable control logic, allowing callers in the locale layer to translate legacy encoded byte ranges into Unicode code points or reverse mappings without runtime table construction.

## Important APIs/data structures
This file is primarily data: it contains about 612 numeric entries and no local C function definitions in the listed source.

## Control flow
There is no runtime control flow in this header; consumers include it to obtain declarations, macros, structures, or static table initializers. Build-time inclusion order and exact table shape are therefore the meaningful flow constraints.

## Dependencies
The listed source has no preprocessor include lines and depends on the includer or build system to place its data in the correct declaration context.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible. Table entry order is the contract; inserting or deleting values would silently corrupt character conversion results.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results. Table validation should use known encoded character vectors because ordinary compilation only proves syntax, not mapping correctness.
