# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/Makefile.inc

## Purpose
This makefile fragment adds coded character set conversion sources and binary conversion-table handling for newlib iconv. It is active only when iconv support is enabled, with an additional EL/IX level guard around most compiled interfaces.

## Important APIs/data structures
- `ENABLE_NEWLIB_ICONV` gates this fragment's source and binary-table inclusion.
- `ELIX_LEVEL_1` excludes the listed EL/IX level 2 conversion interfaces when set.
- `libc_a_SOURCES` is appended with generated `ccsbi.c` and many coded character set source files.
- `include %D%/binary/Makefile.inc` brings in binary `.cct` data handling for iconv character-set tables.

## Control flow
When `ENABLE_NEWLIB_ICONV` is true, the fragment enters the iconv block. Inside it, if `ELIX_LEVEL_1` is false, it appends the coded character set sources to `libc_a_SOURCES`. After that conditional source list, it includes the binary table makefile fragment.

## Dependencies
The fragment depends on the parent iconv makefile to include it with `%D%` set to the ccs directory. It references `ccsbi.c`, ISO-8859 variants, Windows code pages, KOI8 variants, `iso_ir_111.c`, Big5, CP code pages, JIS, KS X 1001, and CNS 11643 plane sources. It also depends on `%D%/binary/Makefile.inc`.

## Integration points
This file is the ccs-layer build hook underneath `iconv/Makefile.inc`. The listed sources provide conversion tables or algorithms used by iconv's higher-level conversion engine, while the binary include connects generated or prebuilt `.cct` assets to the build when iconv is enabled.

## Risks
The source list is long and manually maintained, so missing a new ccs file or keeping a removed one would affect build completeness. EL/IX level gating can intentionally omit these interfaces, so tests must account for reduced builds. The binary include is inside the iconv-enabled block; moving it would change data availability.

## Test/build signals
Iconv-enabled, non-EL/IX-level-1 builds should compile each listed ccs source into the libc archive. EL/IX level 1 builds should skip the level 2 source list. Build logs should also show the binary makefile fragment contributing the expected `.cct` data handling when iconv is enabled.
