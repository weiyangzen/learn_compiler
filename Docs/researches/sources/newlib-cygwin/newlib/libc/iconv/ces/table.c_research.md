# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/table.c

## Purpose

`table.c` implements the generic table-based CES converter for encodings whose conversion can be represented by CCS lookup tables. It supports built-in CCS descriptors and, when enabled, external CCS table files.

## Important APIs and Data Structures

- `iconv_ccs_desc_t` instances hold table type, bit width, optimization mode, and table pointer for one initialized conversion.
- `_iconv_to_ucs_ces_handlers_table` and `_iconv_from_ucs_ces_handlers_table` export the converter interface.
- `find_code_speed`, `find_code_speed_8bit`, and `find_code_size` implement reverse and 16-bit lookup strategies.
- `load_file` loads external `.cct`-style table data when `_ICONV_ENABLE_EXTERNAL_CCS` is enabled.

## Control Flow

Initialization searches the built-in `_iconv_ccs` registry for the requested encoding and allocates a descriptor pointing at the requested direction's table. If no built-in table is found and external CCS loading is enabled, it loads the table file and initializes a descriptor from the file header. To-UCS conversion validates input length, reads either one byte or two big-endian bytes, looks up UCS through direct, speed, or size tables, and advances the input on success. From-UCS conversion rejects values outside UCS-2 or `INVALC`, finds the target code, checks output space, writes one or two bytes, and advances output pointers. Close frees external table memory and the descriptor.

## Dependencies

The file includes `cesbi.h`, `_ansi.h`, `reent.h`, `newlib.h`, `sys/types.h`, `string.h`, `stdlib.h`, `unistd.h`, `fcntl.h`, `sys/iconvnls.h`, `../lib/endian.h`, `../lib/local.h`, `../lib/ucsconv.h`, and `../ccs/ccs.h`. It depends on the built-in CCS registry `_iconv_ccs` and generated CCS table formats.

## Integration Points

Many single-byte encodings, Windows code pages, ISO-8859 variants, KOI8 variants, and table-backed multibyte CCSes flow through this converter. `euc.c` and `table-pcs.c` also call these handlers as sub-converters.

## Risks

The 8-bit reverse lookup has special handling for byte `0xFF` because `0xFF` marks invalid entries in data blocks; generated tables must preserve the separate real mapping word. 16-bit table conversion assumes big-endian external byte order for encoded data. External loading trusts header offsets and lengths after validation, so malformed table files are a sensitive path. Several operations cast unaligned byte buffers to `ucs2_t *` or `__uint16_t *`, which may matter on strict-alignment targets.

## Test and Build Signals

Tests should cover built-in 8-bit tables, built-in 16-bit tables if configured, size-optimized and speed-optimized paths, invalid characters, insufficient input, insufficient output, byte `0xFF` reverse mappings, and external CCS loading. Build variants should include `_ICONV_ENABLE_EXTERNAL_CCS` and `TABLE_USE_SIZE_OPTIMIZATION`.
