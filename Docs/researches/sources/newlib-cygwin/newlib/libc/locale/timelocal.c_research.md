# Research: sources/newlib-cygwin/newlib/libc/locale/timelocal.c

## Purpose
defines C defaults for date/time names and formats and the loader for `LC_TIME` category records.

## Important APIs/Data Structures
Functions observed: `__set_lc_time_from_win`, `__time_load_locale`. Macros/constants observed: `LCTIME_SIZE`. Structures observed: `__lc_cats`, `lc_time_T`. The dominant shared data structure is `struct __locale_t`, with category records declared in `setlocale.h`.

## Control Flow
`__time_load_locale` parses packed time-locale strings into `struct lc_time_T`, preserves C defaults when requested, and publishes parsed pointers plus the backing buffer to the locale object.

## Dependencies
Observed includes: `"setlocale.h"`, `<stddef.h>`, `<sys/cdefs.h>`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This file is a category loader consumed by `__loadlocale`/locale setup paths and by query APIs such as `localeconv` or `nl_langinfo` through category getters.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 192 lines.
