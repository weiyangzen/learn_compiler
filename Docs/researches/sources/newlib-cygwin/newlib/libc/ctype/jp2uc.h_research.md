# Research: sources/newlib-cygwin/newlib/libc/ctype/jp2uc.h

## Purpose
This large table header stores EUC-JP-to-Unicode mapping data used by jp2uc.c.

## Important APIs/Data Structures
Important data structures are static unsigned short arrays a1, a2, a6, a7, a8, b02cf, d02f4 and the unsigned char a3 marker table. The tables cover contiguous and sparse Japanese character ranges.

## Control Flow
There is no independent control flow; jp2uc.c indexes these arrays after translating JIS or SJIS input into EUC-JP-style byte pairs.

## Dependencies
It depends on inclusion by jp2uc.c and on the indexing formulas in that file matching each array's range and hole encoding.

## Integration Points
The header is the data plane for _jp2uc_l and therefore indirectly for wide ctype and case conversion in Japanese locales on non-Cygwin multibyte builds.

## Risks
Because the arrays are static definitions in a header, including it in more than one translation unit would duplicate storage. Off-by-one errors in callers can index thousands of entries incorrectly.

## Test/Build Signals
Build signals are successful compilation of jp2uc.c and runtime mapping tests for low a1/a2/a3 ranges and high b02cf/d02f4 ranges.
