# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/koi8_u.c

## Purpose

This generated source file implements the Newlib iconv CCS table data for `koi8_u`, the Ukrainian extension of KOI8-R. It supplies both directions of table-driven conversion between the 8-bit KOI8-U code space and UCS when the corresponding iconv feature macros are enabled.

KOI8-U keeps the ASCII-compatible lower half and much of the KOI8-R Russian Cyrillic layout, while replacing selected upper-half box-drawing positions with Ukrainian Cyrillic letters such as `U+0454/U+0404`, `U+0456/U+0406`, `U+0457/U+0407`, and `U+0491/U+0490`.

## Important APIs and Data Structures

- `to_ucs_speed_koi8_u[]`: a 256-entry `static const __uint16_t` direct mapping table from KOI8-U byte to UCS.
- `from_ucs_speed_koi8_u[]`: a packed `static const unsigned char` reverse lookup table. It contains a heading block, data blocks for mapped Unicode ranges, `INVBLK` markers for absent blocks, and `0xff` invalid-entry markers.
- `W(word)`: expands a 16-bit word into byte order suitable for the target platform, based on `BYTE_ORDER`.
- `_iconv_ccs_koi8_u`: exported `const iconv_ccs_t` descriptor for the generic iconv CCS layer. It identifies this table as `ICONV_CCS_KOI8_U` and `TABLE_8BIT`.

## Control Flow

The outer preprocessor guard removes the entire implementation unless `ICONV_TO_UCS_CCS_KOI8_U` or `ICONV_FROM_UCS_CCS_KOI8_U` is defined. Inside that guard, the to-UCS table is compiled only for `ICONV_TO_UCS_CCS_KOI8_U`, and the from-UCS table is compiled only for `ICONV_FROM_UCS_CCS_KOI8_U`.

At runtime, there are no functions in this file. The iconv table engine reads `_iconv_ccs_koi8_u`, indexes `to_ucs_speed_koi8_u[]` for byte-to-UCS conversions, and decodes the packed reverse table for UCS-to-byte conversions. Unmapped reverse entries are represented by `0xff`, with an explicit real mapping record at the beginning to disambiguate the valid KOI8-U `0xff` byte.

## Dependencies

This file uses `ccsbi.h`, `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h` under the feature guard. Required definitions include:

- Endian constants and `BYTE_ORDER` for `W()`.
- `__uint16_t` for UCS table entries and descriptor casts.
- `INVBLK` for sparse reverse-table heading entries.
- `TABLE_VERSION_1`, `TABLE_8BIT`, and `iconv_ccs_t` for the exported descriptor.
- `ICONV_CCS_KOI8_U`, `ICONV_TO_UCS_CCS_KOI8_U`, and `ICONV_FROM_UCS_CCS_KOI8_U` from the iconv CCS configuration/name headers.

## Integration Points

`_iconv_ccs_koi8_u` is the symbol that connects this generated table to Newlib's iconv CCS registry. The registry/name layer resolves KOI8-U encoding names to `ICONV_CCS_KOI8_U`, and the shared 8-bit table logic consumes the descriptor fields.

The file integrates with the same generated-table format as `koi8_r.c`, but its upper-half table differs at the Ukrainian character positions. It should be treated as a distinct CCS rather than as an alias for KOI8-R.

## Risks

- Manual edits are risky because the file is generated and dense; regeneration should be the normal way to change mappings.
- KOI8-U intentionally trades some box-drawing characters for Ukrainian Cyrillic letters. Consumers that assume KOI8-R-compatible graphics mappings for all upper-half bytes will behave incorrectly.
- Reverse lookup depends on sparse block metadata and `INVBLK`; an incorrect heading entry can make a whole Unicode range unavailable or point into the wrong block.
- The `0xff` invalid marker overlaps a legitimate output byte, so the special real mapping at the start of the reverse table is part of the format contract.
- If only one conversion direction is compiled, `_iconv_ccs_koi8_u` will contain `NULL` for the other table pointer.

## Test and Build Signals

Build checks should cover all combinations of `ICONV_TO_UCS_CCS_KOI8_U` and `ICONV_FROM_UCS_CCS_KOI8_U` used by the configuration system. Conversion tests should include ASCII identity, standard Russian Cyrillic mappings inherited from KOI8-R, Ukrainian-specific code points (`U+0454`, `U+0456`, `U+0457`, `U+0491` and uppercase forms), upper-half bytes that remain box drawing, unmapped Unicode rejection, and round trips through byte `0xff`.
