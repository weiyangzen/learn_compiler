# Research: sources/newlib-cygwin/newlib/libc/locale/newlocale.c

## Purpose
creates or modifies independent locale objects using category masks and locale names.

## Important APIs/Data Structures
Functions observed: `_newlocale_r`, `newlocale`; helper calls include `__get_C_locale`, `__get_locale_env`, `__loadlocale`, `_calloc_r`, `_freelocale_r`, and `_free_r`. Macros/constants observed: `LC_VALID_MASK`. Structures observed: `__locale_t`. The dominant shared data structure is `struct __locale_t`, with category records declared in `setlocale.h`.

## Control Flow
`_newlocale_r` expands `LC_ALL_MASK`, validates masks and names, builds per-category names, reuses unchanged base categories, calls `__loadlocale` for changed non-C categories, transfers owned buffers from base objects, and rolls back allocations on error.

## Dependencies
Observed includes: `"setlocale.h"`, `<errno.h>`, `<locale.h>`, `<newlib.h>`, `<reent.h>`, `<stdlib.h>`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This file implements POSIX locale-object lifecycle or selection APIs that integrate with `setlocale`, reentrancy state, and the shared global/C locale handles.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 226 lines.
