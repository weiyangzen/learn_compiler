# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/ucs-2-internal.c

## Purpose

`ucs-2-internal.c` implements an internal UCS-2 CES that stores 2-byte values in host representation without byte-order conversion and without BOM handling.

## Important APIs and Data Structures

- `_iconv_to_ucs_ces_handlers_ucs_2_internal` exports the internal UCS-2 to-UCS handler table.
- `_iconv_from_ucs_ces_handlers_ucs_2_internal` exports the from-UCS handler table.
- Conversion operates directly on `ucs2_t` values.
- `ucs_2_internal_get_mb_cur_max` reports a maximum character width of 2 bytes.

## Control Flow

From-UCS conversion rejects values above `0xFFFF`, checks for two output bytes, stores the `ucs2_t` value directly into the output buffer, and advances output pointers. To-UCS conversion requires two input bytes, reads a host-order `ucs2_t` directly, checks the same range, and advances input pointers. The handler tables have `NULL` init and close functions because no per-conversion state is needed.

## Dependencies

The file includes `cesbi.h`, `_ansi.h`, `reent.h`, `stdlib.h`, `string.h`, `sys/types.h`, `../lib/local.h`, `../lib/ucsconv.h`, and `../lib/endian.h`.

## Integration Points

The generated CES registry exposes this converter when `UCS_2_INTERNAL` encoding support is enabled. It is likely used for internal wchar/iconv paths where host-order UCS-2 is expected rather than external byte-stream interchange.

## Risks

Directly casting `unsigned char *` to `ucs2_t *` can be sensitive to alignment requirements. Host byte order means data is not portable across machines as an external encoding. Unlike external UCS-2, this internal converter does not reject surrogate or noncharacter ranges beyond the 16-bit width check.

## Test and Build Signals

Tests should cover round-trip host-order values, rejection of values above `0xFFFF`, insufficient input, insufficient output, and operation without init/close state. Alignment-sensitive targets are especially useful for build and runtime validation.
