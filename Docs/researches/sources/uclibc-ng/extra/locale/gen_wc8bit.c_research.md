# Research: sources/uclibc-ng/extra/locale/gen_wc8bit.c

## Purpose
This host generator reads 8-bit charmap pair files and emits `c8tables.h`, containing compact tables for 8-bit locale ctype classification, case conversion, char-to-wide-char, wide-char-to-char, and codeset metadata.

## Important APIs/Data Structures
`charset_data stores per-codeset indexes and conversion tables. Static tables ctype_tbl`, `uplow_tbl`, `c2wc_tbl`, `tt`, `ti`, `and xi hold deduplicated row data for classifications and conversions. Important macros include CTYPE_IDX_SHIFT`, `UPLOW_IDX_SHIFT`, `C2WC_IDX_SHIFT`, `MAX_WCHAR`, `TT_SHIFT`, `TI_SHIFT`, `and II_LEN`.

There are no reusable exported functions; `main` performs validation, generation, and reporting.

## Control Flow
`main` first ensures a UTF-8 host locale is active, trying `en_US.UTF-8` and then entries from `locale -a`. With no charmap arguments it emits a configuration with no 8-bit locale support. With input files, it parses each `{ byte, wchar }` mapping, validates ASCII identity for 7-bit entries, builds byte-to-wide and wide-to-byte maps, deduplicates rows for ctype and upper/lower deltas, optionally builds wide conversion indexes under `DO_WIDE_CHAR`, and prints C macros/static arrays to stdout.

At the end it emits table length macros, `__LOCALE_DATA_CODESET_LIST`, per-codeset feature defines, and size diagnostics on stderr.

## Dependencies
The generator depends on host wide-character classification APIs (`isw*`, `towupper`, `towlower)`, `a UTF-8-capable host locale`, `include/bits/uClibc_ctype.h`, `and charmap .pairs files. Makefile.in compiles it with -D__UCLIBC_GEN_LOCALE`, `-DCTYPE_PACKED=1`, `and optionally -DDO_WIDE_CHAR=1`.

## Integration Points
`Makefile.in runs gen_wc8bit over paths listed in codesets.txt to create c8tables.h. gen_locale.c`, `gen_ldc.c`, `and gen_mmap.c include that generated header`, `and uClibc_locale_data.h` concatenates it for consumers.

## Risks
The implementation has fixed limits for number of codesets, codeset-list byte size, and `MAX_WCHAR`. It depends on host classification behavior matching target expectations. Missing UTF-8 locales cause a hard failure. Pair-file syntax is strict and parsing errors abort generation.

## Test/Build Signals
Signals include successful UTF-8 locale selection, processing messages for every charmap, generated `__CTYPE_HAS_8_BIT_LOCALES`, `nonzero table lengths`, `__CTYPE_HAS_CODESET_*` defines, and stderr size summaries. Minimal locale builds should generate only ASCII and ISO-8859-1 inputs.
