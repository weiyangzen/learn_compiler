# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/ucs-4-internal.c

## Purpose

`ucs-4-internal.c` implements an internal fixed-width UCS-4 CES using host-order 4-byte values without BOM handling or external byte-order conversion.

## Important APIs and Data Structures

- `_iconv_to_ucs_ces_handlers_ucs_4_internal` exports the to-UCS handler table.
- `_iconv_from_ucs_ces_handlers_ucs_4_internal` exports the from-UCS handler table.
- Conversion reads and writes `ucs4_t` values directly.
- `ucs_4_internal_get_mb_cur_max` reports the maximum byte count used by the iconv framework.

## Control Flow

From-UCS conversion rejects values above `0x7FFFFFFF`, checks for `sizeof(ucs4_t)` output bytes, writes the host-order value directly, and advances output pointers. To-UCS conversion checks for `sizeof(ucs4_t)` input bytes, reads a host-order value, rejects values above `0x7FFFFFFF`, and advances input pointers. No init or close state is needed.

## Dependencies

The file includes `cesbi.h`, `_ansi.h`, `reent.h`, `stdlib.h`, `string.h`, `sys/types.h`, `../lib/local.h`, `../lib/ucsconv.h`, and `../lib/endian.h`.

## Integration Points

The generated CES registry exposes this converter for `UCS_4_INTERNAL` when enabled. It is an internal representation converter, not a portable external UCS-4 stream implementation.

## Risks

The `get_mb_cur_max` function returns `2` even though conversion consumes and emits `sizeof(ucs4_t)` bytes, which appears inconsistent and could affect callers that use maximum character width for buffer sizing. Direct casts to `ucs4_t *` can be alignment-sensitive. Host byte order and host type size assumptions make this unsuitable as an interchange encoding.

## Test and Build Signals

Tests should cover direct host-order round trips, rejection above `0x7FFFFFFF`, short input, insufficient output, and any callers that inspect `mb_cur_max`. A specific test around reported maximum width versus actual 4-byte conversion would expose the notable inconsistency.
