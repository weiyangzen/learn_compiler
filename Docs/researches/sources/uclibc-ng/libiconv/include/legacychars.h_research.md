# Research: sources/uclibc-ng/libiconv/include/legacychars.h

## Purpose
Defines the shared Unicode pool referenced by compressed legacy codepage tables.

## Important APIs/Data Structures
Contains unsigned short Unicode scalar values. The first 256 byte values are elided by design; indices above 255 in codepage payloads reference this table offset by 256.

## Control Flow
No standalone flow. `legacy_map` returns direct byte values below 256 or indexes this array for extended characters.

## Dependencies
Depends on being textually included by `iconv.c` in the correct initializer context. The data has no include guards because it is not a standalone header API.

## Integration Points
Integrated only through `sources/uclibc-ng/libiconv/iconv.c`; `Makefile.in` adds the include directory so these generated data fragments can be found.

## Risks
The data encoding is dense and positional. Reordering, changing dimensions, or adding braces/guards can break compile-time initializers or runtime lookup math. Mapping bugs show up as silent conversion substitutions or `EILSEQ` for valid byte sequences.

## Test/Build Signals
Build signal is successful compilation of `iconv.c` with this fragment included. Test signals are round-trip conversion vectors for encodings that use the table, plus unmapped-character substitution behavior.
