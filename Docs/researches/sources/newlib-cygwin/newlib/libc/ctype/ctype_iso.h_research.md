# Research: sources/newlib-cygwin/newlib/libc/ctype/ctype_iso.h

## Purpose
This header provides byte classification table fragments for ISO-8859 single-byte charsets.

## Important APIs/Data Structures
It defines _CTYPE_ISO_8859_*_128_254 and _CTYPE_ISO_8859_*_255 macros for ISO-8859-1, -2, -3, -4, -5, -6, -7, -8, -9, -10, -11, -13, -14, -15, and -16.

## Control Flow
There is no runtime flow; ctype_.c expands these fragments into locale-specific ctype arrays when ISO extended charsets are enabled.

## Dependencies
It depends on ctype flag macros such as _U, _L, _P, _S, _B, and _C from ctype.h.

## Integration Points
The table fragments are selected by __set_ctype for ISO charset names and feed all byte ctype and byte case-conversion routines under matching locales.

## Risks
The file encodes locale policy as preprocessor data, so review mistakes are hard to detect visually. Unsupported or misspelled charset names fall back to the default table rather than these fragments.

## Test/Build Signals
Build signals are successful ctype_.c preprocessing with _MB_EXTENDED_CHARSETS_ISO and classification tests for high-bit ISO-8859 bytes.
