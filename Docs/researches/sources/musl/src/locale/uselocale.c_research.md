# Research: sources/musl/src/locale/uselocale.c

## Purpose
This file implements uselocale for switching the calling thread between global and thread-local locale objects. It manages the special LC_GLOBAL_LOCALE handle and returns the previous effective per-thread locale.

## Important APIs/data structures
Functions: __uselocale.

## Control flow
The locale mutation path builds candidate category maps, compares them with builtin locale objects, and updates process or thread locale state under the locale lock where needed. Failure paths leave the previous locale state intact. Key branches cover locale category selection, thread or process locking, weak aliases.

## Dependencies
Includes: "locale_impl.h", "pthread_impl.h", "libc.h".

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols. Weak aliases present: __uselocale, uselocale.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
