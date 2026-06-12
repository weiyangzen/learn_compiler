# Research: sources/newlib-cygwin/newlib/libc/locale/lmonetary.c

## Purpose
defines monetary-format C defaults and the loader for `LC_MONETARY` fields used by `localeconv` and `nl_langinfo`.

## Important APIs/Data Structures
Functions observed: `__monetary_load_locale`, `__set_lc_monetary_from_win`, `cnv`. Macros/constants observed: `LCMONETARY_SIZE`. Structures observed: `__lc_cats`, `lc_monetary_T`. The dominant shared data structure is `struct __locale_t`, with category records declared in `setlocale.h`.

## Control Flow
`__monetary_load_locale` converts packed locale data into `struct lc_monetary_T`, normalizes numeric CHAR_MAX fields through `cnv`, and updates category pointer/buffer state.

## Dependencies
Observed includes: `"setlocale.h"`, `<limits.h>`, `<stdlib.h>`, `<sys/cdefs.h>`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This file is a category loader consumed by `__loadlocale`/locale setup paths and by query APIs such as `localeconv` or `nl_langinfo` through category getters.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 133 lines.
