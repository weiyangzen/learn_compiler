# Research: sources/newlib-cygwin/newlib/libc/locale/duplocale.c

## Purpose
duplicates a `locale_t` by copying category state and reloading owned category buffers when locale-info storage is enabled.

## Important APIs/Data Structures
Functions observed: `_duplocale_r`, `duplocale`; helper calls include `__get_C_locale`, `__get_global_locale`, `__loadlocale`, `_calloc_r`, and `_free_r`. Structures observed: `__locale_t`. The dominant shared data structure is `struct __locale_t`, with category records declared in `setlocale.h`.

## Control Flow
`_duplocale_r` maps `LC_GLOBAL_LOCALE`, returns the static C locale unchanged, copies category metadata, reloads non-C category buffers with `__loadlocale`, allocates a new object with `_calloc_r`, and unwinds any partially copied buffers on failure.

## Dependencies
Observed includes: `"setlocale.h"`, `<locale.h>`, `<newlib.h>`, `<reent.h>`, `<stdlib.h>`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This file implements POSIX locale-object lifecycle or selection APIs that integrate with `setlocale`, reentrancy state, and the shared global/C locale handles.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 102 lines.
