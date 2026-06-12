# Research: sources/musl/src/locale/setlocale.c

## Purpose
This file implements setlocale for process-global locale state. It parses category names and composite locale strings, resolves locale maps, updates the global locale under lock, and reports the active locale name back to callers.

## Important APIs/data structures
Tables/arrays: buf, part. Data structures referenced or defined: struct __locale_map, struct __locale_struct.

## Control flow
The locale mutation path builds candidate category maps, compares them with builtin locale objects, and updates process or thread locale state under the locale lock where needed. Failure paths leave the previous locale state intact. Key branches cover locale category selection, thread or process locking, mmap/brk memory mapping, polynomial evaluation.

## Dependencies
Includes: <locale.h>, <stdlib.h>, <string.h>, "locale_impl.h", "libc.h", "lock.h". Notable external calls/macros visible in the file include memcpy, strlen.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
