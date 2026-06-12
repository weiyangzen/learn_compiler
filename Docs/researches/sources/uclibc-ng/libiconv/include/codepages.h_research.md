# Research: sources/uclibc-ng/libiconv/include/codepages.h

## Purpose
Supplies the packed legacy single-byte code page tables appended into `iconv.c`'s `charmaps` blob.

## Important APIs/Data Structures
Contains string literal fragments: aliases, a table-size/elision byte, and compressed 5-byte-per-4-character mapping payloads for ISO-8859 and related code pages.

## Control Flow
The file has no independent control flow. At compile time it is included inside the `charmaps` initializer; at runtime `find_charmap` walks aliases and `legacy_map` decodes the compressed payload.

## Dependencies
Depends on being textually included by `iconv.c` in the correct initializer context. The data has no include guards because it is not a standalone header API.

## Integration Points
Integrated only through `sources/uclibc-ng/libiconv/iconv.c`; `Makefile.in` adds the include directory so these generated data fragments can be found.

## Risks
The data encoding is dense and positional. Reordering, changing dimensions, or adding braces/guards can break compile-time initializers or runtime lookup math. Mapping bugs show up as silent conversion substitutions or `EILSEQ` for valid byte sequences.

## Test/Build Signals
Build signal is successful compilation of `iconv.c` with this fragment included. Test signals are round-trip conversion vectors for encodings that use the table, plus unmapped-character substitution behavior.
