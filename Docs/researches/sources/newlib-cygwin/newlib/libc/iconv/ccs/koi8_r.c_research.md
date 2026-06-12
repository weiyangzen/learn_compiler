# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/koi8_r.c

## Purpose

This generated source file contributes the Newlib iconv coded character set (CCS) tables for the `koi8_r` encoding. It supplies direct 8-bit byte-to-UCS mappings and the inverse UCS-to-byte lookup data used by the table-driven iconv CCS layer when `ICONV_TO_UCS_CCS_KOI8_R` and/or `ICONV_FROM_UCS_CCS_KOI8_R` are enabled at build time.

KOI8-R is represented as a single-byte `TABLE_8BIT` encoding. Bytes `0x00` through `0x7f` map to ASCII/control code points unchanged. The upper half maps box drawing, block drawing, mathematical/punctuation symbols, `Ё/ё`, and Russian Cyrillic letters into Unicode code points.

## Important APIs and Data Structures

- `to_ucs_speed_koi8_r[]`: a `static const __uint16_t` array with 256 entries. The iconv implementation can index it directly by input byte to obtain the UCS code point.
- `from_ucs_speed_koi8_r[]`: a `static const unsigned char` packed table for reverse lookup. It starts with a real mapping sentinel record for Unicode `0x042A`, because byte `0xff` is a valid KOI8-R output value while `0xff` is also used in table blocks to mark invalid entries.
- `W(word)`: an endian-aware macro that emits a 16-bit table word as bytes according to `BYTE_ORDER`.
- `_iconv_ccs_koi8_r`: the exported `const iconv_ccs_t` descriptor. It records `TABLE_VERSION_1`, `ICONV_CCS_KOI8_R`, `TABLE_8BIT`, and conditional pointers to the forward and reverse tables.

## Control Flow

The file itself has no runtime control flow beyond static initialization. Compilation is gated by the outer `#if defined (ICONV_TO_UCS_CCS_KOI8_R) || defined (ICONV_FROM_UCS_CCS_KOI8_R)`.

When to-UCS support is enabled, the build includes `to_ucs_speed_koi8_r[]`; conversion callers can map one byte by indexing the array. When from-UCS support is enabled, the build includes `from_ucs_speed_koi8_r[]`; the shared CCS lookup code interprets the heading block and per-plane blocks to resolve Unicode code points to KOI8-R bytes or reject unmapped code points. The final `iconv_ccs_t` descriptor exposes whichever table pointers were compiled in and uses `NULL` for disabled directions.

## Dependencies

This file includes `ccsbi.h` unconditionally, then, under the feature guard, includes `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h`. It depends on:

- `BYTE_ORDER`, `LITTLE_ENDIAN`, and `BIG_ENDIAN` from system parameter headers for the `W()` packing macro.
- `__uint16_t` for UCS values and descriptor casts.
- `INVBLK`, `TABLE_VERSION_1`, `TABLE_8BIT`, `iconv_ccs_t`, and the `ICONV_CCS_KOI8_R` name constant from the iconv CCS headers.
- Build configuration macros named `ICONV_TO_UCS_CCS_KOI8_R` and `ICONV_FROM_UCS_CCS_KOI8_R`.

## Integration Points

The exported symbol `_iconv_ccs_koi8_r` is the integration point consumed by the wider iconv CCS registry. Its `ICONV_CCS_KOI8_R` identifier connects the descriptor to the encoding-name lookup tables and lets the generic table engine select this data for KOI8-R conversions.

The file follows the generated CCS-table pattern used by neighboring encodings in `newlib/libc/iconv/ccs`: a forward table, a reverse speed table, and a descriptor. It is expected to be compiled only when selected by the iconv build options, which keeps unused CCS tables out of constrained Newlib builds.

## Risks

- The source is generated and explicitly marked not to edit. Manual changes risk diverging from the generation inputs and from adjacent CCS tables.
- Reverse lookup uses `0xff` as an invalid marker even though KOI8-R byte `0xff` is real; the leading real-mapping record is therefore semantically important. Removing or reordering it can break round trips for Unicode `0x042A`.
- `W()` depends on a valid `BYTE_ORDER`; unsupported or incorrectly configured targets fail compilation or pack reverse-table words incorrectly.
- The table is dense and hard to review manually. Off-by-one edits in the 256-entry forward table or in block offsets would produce silent character corruption.
- Conditional compilation can produce descriptors with one direction set to `NULL`; callers must honor missing direction support rather than assuming both tables exist.

## Test and Build Signals

Useful build signals are successful compilation with `ICONV_TO_UCS_CCS_KOI8_R`, `ICONV_FROM_UCS_CCS_KOI8_R`, and both directions enabled on little-endian and big-endian targets. Runtime checks should cover ASCII identity mappings, representative box-drawing bytes, `Ё/ё`, Russian Cyrillic letters, unmapped Unicode rejection, and round trips that include KOI8-R byte `0xff` for `U+042A`.
