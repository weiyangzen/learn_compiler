# Research: sources/newlib-cygwin/newlib/libc/locale/lnumeric.c

## Purpose
defines numeric-format C defaults and the loader for decimal point, thousands separator, grouping, and optional wide strings.

## Important APIs/Data Structures
Functions observed: `__numeric_load_locale`, `__set_lc_numeric_from_win`. Macros/constants observed: `LCNUMERIC_SIZE`. Structures observed: `__lc_cats`, `lc_numeric_T`. The dominant shared data structure is `struct __locale_t`, with category records declared in `setlocale.h`.

## Control Flow
`__numeric_load_locale` selects C defaults or parses loaded locale data into `struct lc_numeric_T`, then attaches the parsed record and backing buffer to the locale category.

## Dependencies
Observed includes: `"setlocale.h"`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This file is a category loader consumed by `__loadlocale`/locale setup paths and by query APIs such as `localeconv` or `nl_langinfo` through category getters.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 89 lines.
