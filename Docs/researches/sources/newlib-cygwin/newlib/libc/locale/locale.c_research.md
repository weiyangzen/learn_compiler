# Research: sources/newlib-cygwin/newlib/libc/locale/locale.c

## Purpose
implements global locale selection/querying, locale-name parsing, charset dispatch, and the core `__loadlocale` path used by other locale APIs.

## Important APIs/Data Structures
Important exported/internal APIs include `setlocale`, `_setlocale_r`, `__loadlocale`, `__get_locale_env`, `__currentlocale`, `__locale_mb_cur_max`, `__locale_ctype_ptr_l`, and the global objects `__C_locale` and `__global_locale`. Data structures are the shared `struct __locale_t` and per-category storage declared in `setlocale.h`.

## Control Flow
`_setlocale_r` validates categories, resolves environment-driven locale names, loads requested categories, updates global locale state and multibyte conversion hooks, then returns the canonical category or aggregate locale string; helper flows parse charsets, modifiers, and CJK width options.

## Dependencies
Observed includes: `"../ctype/ctype_.h"`, `"../stdlib/local.h"`, `"setlocale.h"`, `<errno.h>`, `<limits.h>`, `<locale.h>`, `<newlib.h>`, `<reent.h>`, `<stdlib.h>`, `<string.h>`, `<wchar.h>`. The implementation relies on `setlocale.h` for locale object layout and on newlib reentrancy/allocation conventions where visible.

## Integration Points
This is the central integration point tying environment variables, charset aliases, category loaders, conversion hooks, global locale state, and public `setlocale` together.

## Risks
Locale code is sensitive to ownership of category buffers, static C-locale records, feature macros such as `_MB_CAPABLE` and `__HAVE_LOCALE_INFO__`, and exact category indexing. Mistakes can cause leaks, double frees, wrong charset conversion hooks, or locale queries returning pointers into freed storage.

## Test/Build Signals
Build signals include compiling this file through `locale/Makefile.inc` and running locale API tests around C/POSIX locales, environment-derived locale names, multibyte charsets, and locale-object create/duplicate/free flows. Source size observed: 1033 lines.
