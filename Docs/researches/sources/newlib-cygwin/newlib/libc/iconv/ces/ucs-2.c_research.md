# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/ucs-2.c

## Purpose

`ucs-2.c` implements external UCS-2, UCS-2BE, and UCS-2LE CES converters. It handles fixed two-byte UCS values without BOM support and rejects invalid UCS-2 code ranges.

## Important APIs and Data Structures

- `UCS_2_BIG_ENDIAN` and `UCS_2_LITTLE_ENDIAN` identify the active byte order.
- `ucs_2_init` allocates an `int` state value based on the encoding name.
- `_iconv_to_ucs_ces_handlers_ucs_2` and `_iconv_from_ucs_ces_handlers_ucs_2` export the handler tables.
- Endian helpers include `ICONV_HTOBES`, `ICONV_HTOLES`, `ICONV_BETOHS`, and `ICONV_LETOHS`.

## Control Flow

Initialization treats `ucs_2le` as little-endian and all other supported UCS-2 names as big-endian. From-UCS conversion rejects surrogate code points and values at or above `0xFFFE`, checks output space, writes two bytes in the selected byte order, and advances the output pointer. To-UCS conversion checks for two input bytes, reads according to the selected byte order, rejects the same invalid ranges, and advances input on success. Close frees the allocated byte-order state.

## Dependencies

The file includes `cesbi.h`, `_ansi.h`, `reent.h`, `stdlib.h`, `string.h`, `sys/types.h`, `../lib/local.h`, `../lib/ucsconv.h`, and `../lib/endian.h`.

## Integration Points

`cesbi.h` enables these handlers for UCS-2, UCS-2BE, and UCS-2LE encoding macros. The generated CES registry maps those encoding names to this fixed-width converter.

## Risks

BOM is explicitly unsupported, so generic `UCS-2` is treated as big-endian rather than detecting byte order from input. The code casts byte buffers to `ucs2_t *`, which may be problematic for unaligned buffers on some targets. Rejecting all values `>= 0xFFFE` also rejects `0xFFFF`, matching the file comment.

## Test and Build Signals

Tests should cover BE and LE byte order, default UCS-2 behavior, surrogate rejection, `0xFFFE` and `0xFFFF` rejection, short input, small output buffers, and successful round trips for boundary valid values.
