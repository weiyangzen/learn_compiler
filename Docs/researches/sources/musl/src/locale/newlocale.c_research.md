# Research: sources/musl/src/locale/newlocale.c

## Purpose
This file implements newlocale for constructing or updating locale_t objects from a category mask and locale name. It reuses builtin C and UTF-8 locale objects when possible and allocates only when a composite locale cannot be represented by existing static objects.

## Important APIs/data structures
Functions: __loc_is_allocated, do_newlocale, __newlocale. Macros/constants: malloc, calloc, realloc, free. Data structures referenced or defined: struct __locale_struct.

## Control flow
The locale mutation path builds candidate category maps, compares them with builtin locale objects, and updates process or thread locale state under the locale lock where needed. Failure paths leave the previous locale state intact. Key branches cover locale category selection, thread or process locking, mmap/brk memory mapping, weak aliases, polynomial evaluation.

## Dependencies
Includes: <stdlib.h>, <string.h>, <pthread.h>, "locale_impl.h", "lock.h". Notable external calls/macros visible in the file include malloc, calloc, realloc, free, memcmp.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols. Weak aliases present: __newlocale, newlocale.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
