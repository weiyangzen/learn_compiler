# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/iso_ir_111.c

## Purpose
This generated file provides Newlib iconv CCS tables for `iso_ir_111`, an 8-bit Cyrillic character set. It enables table-driven conversion between ISO-IR-111 bytes and UCS values.

## Important APIs/Data Structures
The exported descriptor is `const iconv_ccs_t _iconv_ccs_iso_ir_111`, marked with `ICONV_CCS_ISO_IR_111` and `TABLE_8BIT`. `to_ucs_speed_iso_ir_111[]` is the 512-byte byte-to-UCS table. `from_ucs_speed_iso_ir_111[]` is the 1282-byte reverse table with `W(0x042A)` storing the real byte `0xFF` mapping.

## Control Flow
The file body is guarded by `ICONV_TO_UCS_CCS_ISO_IR_111` or `ICONV_FROM_UCS_CCS_ISO_IR_111`. The descriptor is compiled under that wrapper and conditionally references each directional table.

## Dependencies
The source uses the shared CCS generated-table ABI and metadata from `ccsbi.h`, `ccs.h`, and `ccsnames.h`, plus byte-order definitions from `sys/param.h`. The reverse table uses `INVBLK` and endian-aware `W(word)` entries.

## Integration Points
Iconv can expose `_iconv_ccs_iso_ir_111` as the ISO-IR-111 CCS descriptor. Runtime conversion is handled by the common 8-bit table interpreter through descriptor pointers.

## Risks
ISO-IR-111 is another Cyrillic mapping and must not be conflated with ISO-8859-5, CP855, or CP866. The real byte `0xFF` maps to `U+042A`, so invalid-marker handling is especially important. Generated data should remain synchronized with the table-generation source.

## Test/Build Signals
Tests should cover Cyrillic letter mappings, byte `0xFF`/`U+042A`, ASCII identity, reverse failures for unmapped UCS values, full byte sweep, and separate direction macro builds.
