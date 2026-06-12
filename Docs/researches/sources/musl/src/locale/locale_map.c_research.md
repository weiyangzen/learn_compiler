# Research: sources/musl/src/locale/locale_map.c

## Purpose
This file resolves locale names to internal locale-map objects. It handles environment fallback, builtin C/POSIX/C.UTF-8 cases, optional MUSL_LOCPATH mappings, message catalog lookup, and caching of loaded locale maps behind musl locale locking.

## Important APIs/data structures
Tables/arrays: envvars, __locale_lock, buf. Macros/constants: malloc, calloc, realloc, free. Data structures referenced or defined: struct __locale_map.

## Control flow
Locale lookup starts with explicit name or environment fallback, validates the name, handles builtin locales, scans the cache, optionally maps files from MUSL_LOCPATH, and finally creates a placeholder map when no locale file exists. Key branches cover locale category selection, thread or process locking, mmap/brk memory mapping.

## Dependencies
Includes: <locale.h>, <string.h>, <sys/mman.h>, <stdlib.h>, "locale_impl.h", "libc.h", "lock.h", "fork_impl.h". Notable external calls/macros visible in the file include malloc, calloc, realloc, free, memcpy, strcmp.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible. Path validation and secure-mode behavior are important because locale files can be environment-selected.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
