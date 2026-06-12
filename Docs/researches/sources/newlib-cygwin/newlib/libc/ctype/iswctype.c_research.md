# Research: sources/newlib-cygwin/newlib/libc/ctype/iswctype.c

## Purpose
This file implements descriptor-driven non-locale wide-character classification.

## Important APIs/Data Structures
The exported API is iswctype(wint_t c, wctype_t desc). It consumes WC_* descriptor constants from local.h and dispatches to concrete isw* predicates.

## Control Flow
A switch maps WC_ALNUM through WC_XDIGIT to iswalnum, iswalpha, iswblank, iswcntrl, iswdigit, iswgraph, iswlower, iswprint, iswpunct, iswspace, iswupper, or iswxdigit. Unknown descriptors return 0.

## Dependencies
It depends on _ansi.h, wctype.h, local.h, and all concrete non-locale wide predicate APIs.

## Integration Points
wctype descriptor lookup code can pass descriptors here, and public callers use it as the extensible C99 wide classification entry point.

## Risks
Descriptor numeric values must stay synchronized with local.h and the producer of wctype_t values. Unknown descriptors silently return false.

## Test/Build Signals
Build signals are switch coverage tests for every WC_* descriptor and invalid-descriptor tests returning zero.
