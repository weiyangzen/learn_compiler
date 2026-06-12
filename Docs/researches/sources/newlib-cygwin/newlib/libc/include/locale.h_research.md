# Research: sources/newlib-cygwin/newlib/libc/include/locale.h

## Purpose
This header declares C and POSIX locale categories, locale objects, locale conversion data, and locale management functions.

## Important APIs/data structures
It defines `LC_ALL`, `LC_COLLATE`, `LC_CTYPE`, `LC_MONETARY`, `LC_NUMERIC`, `LC_TIME`, and `LC_MESSAGES`. POSIX.1-2008 builds get category masks and `LC_GLOBAL_LOCALE`. `struct lconv` stores numeric and monetary formatting fields. It declares reentrant locale functions and public `setlocale`, `localeconv`, `newlocale`, `freelocale`, `duplocale`, `uselocale`, and POSIX.1-2024 `getlocalename_l`.

## Control flow
There is no header runtime flow. Implementations set process or thread locale state and return formatting metadata.

## Dependencies
It includes `_ansi.h`, `sys/cdefs.h`, `stddef.h` for `NULL`, and conditionally `sys/_locale.h`.

## Integration points
Locale-aware ctype, langinfo, stdio, string, and iconv/NLS code depend on this API and `locale_t`.

## Risks
Locale category numbering and masks are ABI-visible. `struct lconv` fields are pointers to storage whose lifetime and mutability are implementation-defined.

## Test/build signals
Tests should cover C locale defaults, category-specific changes, locale object duplication/use/free, locale-aware formatting, and feature-profile declarations.
