# Research: sources/newlib-cygwin/newlib/libc/ctype/iswxdigit_l.c

## Purpose
This file implements hexadecimal wide-character classification with locale-aware signature.

## Important APIs/Data Structures
The exported API is iswxdigit_l(wint_t c, struct __locale_t *locale). The central data input is literal ASCII ranges.

## Control Flow
The function performs literal ASCII range comparisons and ignores locale except for the required API parameter.

## Dependencies
It depends on _ansi.h and wctype.h.

## Integration Points
It is compiled through ctype/Makefile.inc in the extended EL/IX set and is used directly by iswctype_l dispatch and by the matching non-locale isw* wrapper.

## Risks
The locale parameter is intentionally unused, so locale-specific digit expectations will not be met. Non-ASCII digit characters are rejected.

## Test/Build Signals
Build signals are successful compilation with and without _MB_CAPABLE plus classification tests for ASCII, representative Unicode categories, and locale conversion boundaries where applicable.
