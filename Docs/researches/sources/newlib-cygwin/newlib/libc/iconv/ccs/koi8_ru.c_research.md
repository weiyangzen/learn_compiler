# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/koi8_ru.c

## Purpose

This generated source file provides Newlib iconv CCS tables for the `koi8_ru` encoding. It defines the direct KOI8-RU byte-to-UCS mapping, the inverse UCS-to-byte speed table, and the exported CCS descriptor used by the generic iconv table engine.

KOI8-RU is an 8-bit Cyrillic encoding variant. Like the related KOI8 files, bytes `0x00` through `0x7f` map to ASCII/control code points. The upper half contains box/block drawing characters, punctuation and symbols, the Russian Cyrillic alphabet, and additional Ukrainian/Belarusian Cyrillic code points such as `U+0454`, `U+0456`, `U+0457`, `U+0491`, `U+045E`, and their uppercase counterparts.

## Important APIs and Data Structures

- `to_ucs_speed_koi8_ru[]`: a `static const __uint16_t` array indexed by KOI8-RU byte to return the UCS code point.
- `from_ucs_speed_koi8_ru[]`: a packed reverse lookup table used to map UCS code points back to KOI8-RU bytes. Its comment notes a special real `0xff` mapping while `0xff` is also the invalid-entry marker.
- `W(word)`: an endian-dependent macro used to encode 16-bit heading/block words in `from_ucs_speed_koi8_ru[]`.
- `_iconv_ccs_koi8_ru`: the exported `const iconv_ccs_t` table descriptor with `TABLE_VERSION_1`, `ICONV_CCS_KOI8_RU`, `TABLE_8BIT`, and optional pointers to the reverse and forward tables.

## Control Flow

This file is static data plus preprocessor selection. The outer guard includes the implementation only when either `ICONV_TO_UCS_CCS_KOI8_RU` or `ICONV_FROM_UCS_CCS_KOI8_RU` is defined.

For byte-to-UCS conversion, the iconv table engine indexes `to_ucs_speed_koi8_ru[]` by the source byte. For UCS-to-byte conversion, the engine interprets the heading block in `from_ucs_speed_koi8_ru[]`, jumps to the relevant 256-entry block when available, and treats `0xff` entries as unmapped except for the explicit real `0xff` mapping record at the start. `_iconv_ccs_koi8_ru` wires those compiled-in tables into the iconv registry-facing descriptor.

## Dependencies

The file includes `ccsbi.h`, and under the feature guard includes `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h`. It relies on:

- `BYTE_ORDER` macros to make the reverse table portable across endian layouts.
- `__uint16_t` and `unsigned char` storage with the sizes assumed by the generated table format.
- `INVBLK` for missing Unicode blocks in the reverse table heading.
- `iconv_ccs_t`, `TABLE_VERSION_1`, and `TABLE_8BIT` from the CCS infrastructure.
- `ICONV_CCS_KOI8_RU`, `ICONV_TO_UCS_CCS_KOI8_RU`, and `ICONV_FROM_UCS_CCS_KOI8_RU` constants/macros.

## Integration Points

The exported `_iconv_ccs_koi8_ru` symbol is consumed by the iconv CCS registry and selected through the `ICONV_CCS_KOI8_RU` name constant. Its shape matches the generated 8-bit CCS descriptor contract used by neighboring files, so the shared conversion code can use KOI8-RU without custom conversion functions.

KOI8-RU is closely related to `koi8_r`, `koi8_u`, and `koi8_uni`, but the upper-half symbol assignments differ. Tests or registry aliases must choose this descriptor only for KOI8-RU names, not interchange it with the nearby KOI8 variants.

## Risks

- The generated file should not be hand-edited; table changes should come from the generator/source mapping inputs.
- KOI8-RU differs from KOI8-R in punctuation and extra Cyrillic positions. Accidentally substituting a neighboring KOI8 table would produce valid-looking but incorrect text.
- The reverse table uses block offsets encoded with `W()`. A byte-order configuration problem corrupts reverse lookup while forward lookup may still appear correct.
- Because `0xff` is both the invalid marker and a valid output byte, the special first record in `from_ucs_speed_koi8_ru[]` must remain aligned with the generic lookup algorithm.
- Directional build macros can intentionally omit one table; integration code must accept `NULL` table pointers for disabled directions.

## Test and Build Signals

Build coverage should compile this file with to-UCS only, from-UCS only, and both directions enabled. Behavioral tests should verify ASCII passthrough, representative punctuation/symbol mappings in the `0x90` range, Ukrainian/Belarusian additions such as `U+0454/U+0404`, `U+0456/U+0406`, `U+0491/U+0490`, normal Russian Cyrillic round trips, unmapped Unicode failures, and the valid `0xff` byte path.
