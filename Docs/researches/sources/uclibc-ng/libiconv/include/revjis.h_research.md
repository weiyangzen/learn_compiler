# Research: sources/uclibc-ng/libiconv/include/revjis.h

## Purpose
Supplies a reverse lookup order for mapping Unicode code points back to JIS X 0208 positions.

## Important APIs/Data Structures
Contains sorted JIS cell indices used with `jis0208` in `uni_to_jis`.

## Control Flow
`uni_to_jis` binary-searches this table, dereferences each candidate through `jis0208`, and returns a JIS row/cell value plus `0x2121` when the Unicode scalar matches.

## Dependencies
Depends on being textually included by `iconv.c` in the correct initializer context. The data has no include guards because it is not a standalone header API.

## Integration Points
Integrated only through `sources/uclibc-ng/libiconv/iconv.c`; `Makefile.in` adds the include directory so these generated data fragments can be found.

## Risks
The data encoding is dense and positional. Reordering, changing dimensions, or adding braces/guards can break compile-time initializers or runtime lookup math. Mapping bugs show up as silent conversion substitutions or `EILSEQ` for valid byte sequences.

## Test/Build Signals
Build signal is successful compilation of `iconv.c` with this fragment included. Test signals are round-trip conversion vectors for encodings that use the table, plus unmapped-character substitution behavior.
