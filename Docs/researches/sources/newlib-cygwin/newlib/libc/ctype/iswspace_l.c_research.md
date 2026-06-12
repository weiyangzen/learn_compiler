# Research: sources/newlib-cygwin/newlib/libc/ctype/iswspace_l.c

## Purpose
This file implements space wide-character classification with locale-aware signature.

## Important APIs/Data Structures
The exported API is iswspace_l(wint_t c, struct __locale_t *locale). The central data input is the generated enum category returned by category().

## Control Flow
Under _MB_CAPABLE the function maps c through _jp2uc_l, calls category(c), and checks Unicode Zs/Zl/Zp plus ASCII control whitespace 0x09 through 0x0d. Without _MB_CAPABLE it falls back to the corresponding byte predicate for c < 0x100.

## Dependencies
It depends on _ansi.h, ctype.h where byte fallbacks are needed, wctype.h, local.h for locale conversion helpers, and categories.h/category() for Unicode categories.

## Integration Points
It is compiled through ctype/Makefile.inc in the extended EL/IX set and is used directly by iswctype_l dispatch and by the matching non-locale isw* wrapper.

## Risks
Correctness depends on generated categories.t/categories.cat and on _jp2uc_l for non-Unicode Japanese locales. Fallback builds only classify byte-range values.

## Test/Build Signals
Build signals are successful compilation with and without _MB_CAPABLE plus classification tests for ASCII, representative Unicode categories, and locale conversion boundaries where applicable.
