# Research: sources/newlib-cygwin/newlib/libc/include/stdlib.h

## Purpose
This public header declares general utilities: allocation, conversion, random generation, process termination, environment access, sorting/searching, multibyte conversion, and numeric helpers.

## Important APIs/data structures
It defines `EXIT_SUCCESS`, `EXIT_FAILURE`, `RAND_MAX`, `MB_CUR_MAX`, comparison callback `__compar_fn_t`, division result types, and declares `abort`, `abs`, `arc4random*`, `atexit`, `atof`, `atoi`, `bsearch`, `calloc`, `div`, `exit`, `free`, `getenv`, `secure_getenv`, `malloc`, `qsort`, `rand`, `realloc`, `strto*`, multibyte functions, alignment allocation, and many `_r` reentrant variants.

## Control flow
Feature macros gate POSIX, C99/C11, GNU, Cygwin, and locale-aware APIs. The header includes machine and platform extension hooks, and fortify wrappers at the end when enabled.

## Dependencies
It includes `<machine/ieeefp.h>`, `"_ansi.h"`, `<stddef.h>`, `<sys/reent.h>`, `<sys/cdefs.h>`, `<machine/stdlib.h>`, optional platform headers, `<sys/_locale.h>`, and optionally `<ssp/stdlib.h>`.

## Integration points
Allocator declarations overlap with `<malloc.h>`, locale types come from `sys/_locale.h`, and reentrant variants integrate with Newlib's `_reent` model.

## Risks
Visibility mistakes can expose unsupported extensions. Allocation attributes and reentrant prototypes must match implementation exactly. Locale and multibyte functions depend on global or reentrant locale state.

## Test/build signals
Tests should cover conversion edge cases, allocation and aligned allocation, environment functions, random APIs, sorting/searching callbacks, process termination hooks, and multibyte conversions.
