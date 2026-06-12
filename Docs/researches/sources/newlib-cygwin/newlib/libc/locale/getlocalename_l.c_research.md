# Research: sources/newlib-cygwin/newlib/libc/locale/getlocalename_l.c

## Purpose
returns the stored locale name for a requested category from an explicit locale object.

## Important APIs/Data Structures
Functions observed: `_getlocalename_l_r`, `getlocalename_l`; helper calls include `__currentlocale`, `__get_global_locale`, and `strcpy`. The dominant shared data structure is `struct __locale_t`, with category records declared in `setlocale.h`.

## Control Flow
`_getlocalename_l_r` validates the category, maps `LC_GLOBAL_LOCALE` to the global locale, falls back to the C locale on non-multibyte builds, and returns the selected category string or `NULL` with `EINVAL`.

## Dependencies
Observed includes: `"setlocale.h"`, `<locale.h>`, `<newlib.h>`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This file implements POSIX locale-object lifecycle or selection APIs that integrate with `setlocale`, reentrancy state, and the shared global/C locale handles.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 84 lines.
