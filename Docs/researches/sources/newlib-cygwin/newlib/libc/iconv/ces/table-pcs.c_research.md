# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/table-pcs.c

## Purpose

`table-pcs.c` implements a wrapper CES converter for 16-bit table encodings that preserve the 7-bit portable character set directly, such as Big5. It extends the generic table converter with fast ASCII passthrough.

## Important APIs and Data Structures

- `_iconv_from_ucs_ces_handlers_table_pcs` is the exported from-UCS handler table.
- `_iconv_to_ucs_ces_handlers_table_pcs` is the exported to-UCS handler table.
- Wrapper functions delegate initialization, close, and `get_mb_cur_max` to the generic table CES handlers.
- Conversion wrappers special-case values below `0x80` and delegate all other values to `_iconv_*_ces_handlers_table`.

## Control Flow

From-UCS conversion first checks for at least one output byte. If the UCS value is below `0x80`, it emits a single byte directly. Otherwise it calls the table converter. To-UCS conversion first checks for one input byte; if the byte is below `0x80`, it consumes one byte and returns it as UCS. Otherwise it delegates to the generic table converter.

## Dependencies

The file includes `cesbi.h`, `_ansi.h`, `reent.h`, `sys/types.h`, `../lib/local.h`, and `../lib/ucsconv.h`. It requires table CES handlers, enabled by `cesdeps.h`.

## Integration Points

The generated CES registry uses this converter for table-PCS encodings such as Big5. It reuses the same CCS table state object allocated by the generic table converter, so external and built-in CCS loading behavior is inherited.

## Risks

The wrapper assumes all bytes below `0x80` map identically to UCS, which is correct only for encodings with a true ASCII-compatible PCS. It checks one byte of output space before delegating, so delegated two-byte conversions still rely on the table converter for full output-space validation. Dependency macros must ensure the table handler symbols are available.

## Test and Build Signals

Tests should cover ASCII passthrough in both directions, non-ASCII Big5 table lookup, insufficient input, one-byte output buffers, and invalid non-ASCII sequences. Link success confirms table handler dependencies are active.
