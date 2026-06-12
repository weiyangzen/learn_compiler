# Research: sources/newlib-cygwin/newlib/libc/locale/freelocale.c

## Purpose
releases locale objects created by `newlocale` or `duplocale` while leaving static/special locale handles untouched.

## Important APIs/Data Structures
Functions observed: `_freelocale_r`, `freelocale`. The dominant shared data structure is `struct __locale_t`, with category records declared in `setlocale.h`.

## Control Flow
`_freelocale_r` returns immediately for NULL, `LC_GLOBAL_LOCALE`, and the static C locale, then frees owned category pointer/buffer pairs before freeing the locale object.

## Dependencies
Observed includes: `"setlocale.h"`, `<locale.h>`, `<newlib.h>`, `<reent.h>`, `<stdlib.h>`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This file implements POSIX locale-object lifecycle or selection APIs that integrate with `setlocale`, reentrancy state, and the shared global/C locale handles.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 64 lines.
