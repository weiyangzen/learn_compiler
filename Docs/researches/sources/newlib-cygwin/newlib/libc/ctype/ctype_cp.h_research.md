# Research: sources/newlib-cygwin/newlib/libc/ctype/ctype_cp.h

## Purpose
This generated-style header provides byte classification table fragments for Windows and DOS code page charsets.

## Important APIs/Data Structures
It defines _CTYPE_CP*_128_254 and _CTYPE_CP*_255 macros for code pages including CP437, CP720, CP737, CP775, CP850, CP852, CP855, CP857, CP858, CP862, CP866, CP874, CP1125, CP1250 through CP1258, CP20866, CP21866, and CP103.

## Control Flow
There is no executable control flow; ctype_.c includes the macros and selects an indexed table based on the configured locale charset.

## Dependencies
It depends on ctype classification bit macros such as _U, _L, _N, _P, _S, _B, and _C being defined by ctype.h before expansion.

## Integration Points
The fragments integrate extended single-byte Windows charset behavior into __set_ctype and therefore into isalpha_l, isupper_l, tolower_l, and related byte APIs.

## Risks
The macro tables are dense and easy to corrupt by hand. A single wrong flag changes classification for a byte value across all locale-aware byte predicates using that code page.

## Test/Build Signals
Build signals are successful preprocessing of ctype_.c with _MB_EXTENDED_CHARSETS_WINDOWS enabled and locale classification tests for representative bytes in each code page.
