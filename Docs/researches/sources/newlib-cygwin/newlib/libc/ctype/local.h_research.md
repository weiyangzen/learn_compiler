# Research: sources/newlib-cygwin/newlib/libc/ctype/local.h

## Purpose
This private ctype header defines internal descriptor constants and Japanese/Unicode conversion hooks shared by wide ctype functions.

## Important APIs/Data Structures
It defines WCT_TOLOWER, WCT_TOUPPER, WC_ALNUM through WC_XDIGIT, and either macros or prototypes for _jp2uc, _jp2uc_l, and _uc2jp_l depending on __CYGWIN__.

## Control Flow
There is no runtime flow; compile-time conditions decide whether Japanese conversion is identity or resolved through jp2uc.c.

## Dependencies
It depends on _ansi.h and locale internals from ../locale/setlocale.h, and it exposes struct __locale_t in helper prototypes.

## Integration Points
iswctype, towctrans, towctrans_l, and the wide _l classifiers use these constants to dispatch descriptor-based classification and transformation.

## Risks
The numeric descriptor values are an internal ABI among ctype files; changing them requires updating every producer and consumer. The comments also flag incomplete non-Unicode locale back-transformation for case conversion.

## Test/Build Signals
Build signals are successful shared compilation of all wide ctype files with consistent WC_* and WCT_* values.
