# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/koi8_uni.c

## Purpose

This generated source file provides Newlib iconv CCS tables for `koi8_uni`, a broader unified KOI8 Cyrillic variant. It contributes the forward byte-to-UCS table, the reverse UCS-to-byte speed table, and the exported `iconv_ccs_t` descriptor for use by the generic iconv table backend.

`koi8_uni` is still a single-byte `TABLE_8BIT` encoding. Its lower half is ASCII-compatible, while its upper half includes box drawing, typographic punctuation, symbols, a broad set of Cyrillic supplement letters, Ukrainian/Belarusian characters, and the Russian Cyrillic alphabet.

## Important APIs and Data Structures

- `to_ucs_speed_koi8_uni[]`: 256-entry `static const __uint16_t` byte-indexed table. Notable upper-half mappings include quotation marks, dashes, copyright/trademark symbols, Cyrillic supplement letters from `U+0401` through `U+040F` and `U+0451` through `U+045F`, `U+0490/U+0491`, and standard Russian letters.
- `from_ucs_speed_koi8_uni[]`: packed reverse mapping table with a heading block and mapped data blocks. It is larger than the reverse tables for the narrower KOI8-R/KOI8-U files because the unified repertoire covers more Unicode code points.
- `W(word)`: endian-aware 16-bit word serializer for the packed reverse table.
- `_iconv_ccs_koi8_uni`: exported descriptor declaring `TABLE_VERSION_1`, `ICONV_CCS_KOI8_UNI`, `TABLE_8BIT`, and conditional pointers to the forward/reverse tables.

## Control Flow

Compilation is controlled by `ICONV_TO_UCS_CCS_KOI8_UNI` and `ICONV_FROM_UCS_CCS_KOI8_UNI`. The source compiles no executable conversion functions; all runtime behavior is delegated to the generic iconv CCS implementation through the descriptor.

For byte-to-UCS conversion, the table engine indexes `to_ucs_speed_koi8_uni[]` directly with the 8-bit input. For UCS-to-byte conversion, it reads the packed reverse table's heading words, selects the block covering the Unicode value, and returns the byte value or reports it unmapped when the entry is `0xff`. The initial reverse-table record handles the valid output byte `0xff` case.

## Dependencies

The source depends on `ccsbi.h`, `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h`. Important external definitions are:

- `BYTE_ORDER`, `LITTLE_ENDIAN`, and `BIG_ENDIAN` for `W()`.
- `__uint16_t` and C object layout compatible with the generated descriptor casts.
- `INVBLK` and the reverse-table format consumed by the CCS backend.
- `iconv_ccs_t`, `TABLE_VERSION_1`, and `TABLE_8BIT`.
- `ICONV_CCS_KOI8_UNI`, `ICONV_TO_UCS_CCS_KOI8_UNI`, and `ICONV_FROM_UCS_CCS_KOI8_UNI`.

## Integration Points

`_iconv_ccs_koi8_uni` is the public table symbol used by the iconv CCS registry. Its name constant separates this unified variant from `koi8_r`, `koi8_u`, and `koi8_ru`; selecting the wrong descriptor would still produce byte-level conversions but with different typographic and Cyrillic supplement mappings.

The file follows the generated CCS module contract used across `newlib/libc/iconv/ccs`, so no variant-specific conversion code is needed. Build-system feature macros decide whether the descriptor has forward, reverse, or bidirectional support.

## Risks

- The broader repertoire means more upper-half byte positions differ from the narrower KOI8 variants, especially around punctuation and Cyrillic supplement letters. Alias mistakes are likely to be visible only in non-Russian text.
- The reverse table is sparse and block-addressed; a wrong block index or endian packing problem can corrupt many reverse mappings at once.
- The table maps `0xa0` to `U+00A0` while `0x9a` also maps to `U+00A0` in the forward table, creating duplicate forward mappings. Reverse lookup must choose the generated canonical byte, so tests should avoid assuming every duplicate round trips to its original byte.
- The generated `0xff` invalid-marker convention requires the special real mapping record for byte `0xff`.
- Because table pointers are conditional, the descriptor can legitimately expose `NULL` for a disabled conversion direction.

## Test and Build Signals

Build signals should include successful compilation under to-UCS only, from-UCS only, and bidirectional macro settings. Tests should cover ASCII identity, typographic punctuation (`U+2018`, `U+2019`, `U+201C`, `U+201D`, dashes), Cyrillic supplement letters (`U+0402` through `U+040F` and lowercase counterparts where mapped), `U+0490/U+0491`, standard Russian Cyrillic round trips, duplicate non-breaking-space behavior, unmapped Unicode rejection, and byte `0xff` handling.
