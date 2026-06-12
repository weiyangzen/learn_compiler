# Research: sources/musl/src/locale/pleval.h

## Purpose
This header publishes the internal plural-expression evaluator interface. It lets locale/message translation code evaluate a plural selection expression for a supplied count without exposing the parser internals.

## Important APIs/data structures
Macros/constants: PLEVAL_H.

## Control flow
There is no runtime control flow in this header; consumers include it to obtain declarations, macros, structures, or static table initializers. Build-time inclusion order and exact table shape are therefore the meaningful flow constraints.

## Dependencies
Includes: <features.h>.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
