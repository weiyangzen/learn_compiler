# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/mktbl.pl

## Purpose

`mktbl.pl` converts text mapping files into Newlib iconv CCS table artifacts. It can emit either C source for built-in CCS tables or binary `.cct` data for external table loading. The script supports 8-bit and 16-bit character code sets, optional plane filtering, speed-optimized tables, and size-optimized tables.

## Important APIs and Data Structures

- Command-line processing uses `Getopt::Std`; file positioning support comes from `IO::Seekable`.
- `%CCSUCS` stores CCS-to-UCS mappings, while `%UCSCCS` stores the first UCS-to-CCS reverse mapping.
- `@ToSpeedTbl`, `@FromSpeedTbl`, `@ToSizeTbl`, and `@FromSizeTbl` hold generated table layouts before output.
- Marker values include `0xFFFF` for invalid codes and invalid blocks, `0x3F` for lossy mappings in binary output, and a special 8-bit invalid byte marker of `0xFF`.
- Output names and guards are templated from the CCS name, such as `_iconv_ccs_%s`, `ICONV_TO_UCS_CCS_%s`, and `ICONV_FROM_UCS_CCS_%s`.

## Control Flow

The script parses options, opens the input mapping and output file, normalizes each non-comment line, extracts configured CCS and UCS columns, and rejects malformed or unsupported mappings. One-to-many mappings and UCS values above 16 bits are marked as lost rather than represented directly. If a plane is specified, mappings outside that plane are skipped and high CCS values are reduced to 16 bits. It then chooses 8-bit or 16-bit generation based on the maximum CCS value, builds the requested table variants, and writes either C source with conditional guards or a binary header followed by endian-specific table payloads.

## Dependencies

The script depends on Perl, `Getopt::Std`, and `IO::Seekable`. Its generated C source depends on `ccsbi.h`, `ccs.h`, `ccsnames.h`, byte-order macros from `<sys/param.h>`, and table constants such as `INVALC`, `INVBLK`, `TABLE_8BIT`, and `TABLE_VERSION_1`.

## Integration Points

Generated C files are consumed by the CCS registry and the generic table CES converter. Generated binary files match the external table loader in `ces/table.c`, including the table header offsets and big/little-endian table variants. The Windows code page sources in this work item are examples of its generated C output.

## Risks

The reverse mapping keeps only the first CCS code for a UCS code, so duplicate mappings are intentionally collapsed. The 8-bit reverse-table format reserves byte `0xFF` as invalid and stores the real UCS mapping for CCS `0xFF` separately, which must stay synchronized with `table.c` lookup logic. One-to-many mappings are lossy, and generated C assumes all represented UCS values fit in 16 bits. Binary output depends on exact header offsets expected by the external table loader.

## Test and Build Signals

Useful checks are regenerated table diffs, successful compilation of generated CCS C files with both to-UCS and from-UCS guards, and external-table loading tests when binary output is enabled. For 8-bit tables, round-tripping representative bytes including `0xFF`, invalid slots, and lossy mappings exercises the special marker handling.
