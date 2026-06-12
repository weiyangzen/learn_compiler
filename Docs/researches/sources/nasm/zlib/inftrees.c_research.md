# Research: sources/nasm/zlib/inftrees.c

## Purpose

`inftrees.c` builds canonical Huffman decoding tables used by inflate for code-length, literal/length, and distance alphabets.

## Important APIs/Data Structures

- `inflate_table(codetype type, unsigned short *lens, unsigned codes, code **table, unsigned *bits, unsigned short *work)` is the core builder.
- `lbase`/`lext` encode deflate length bases and extra-bit metadata for symbols 257..285.
- `dbase`/`dext` encode distance bases and extra-bit metadata for symbols 0..29.
- Local `count[]` and `offs[]` arrays count code lengths and sort symbols; caller-supplied `work[]` stores sorted symbols.

## Control Flow

The function counts code lengths, determines minimum/maximum lengths, adjusts the requested root table size, rejects over-subscribed or invalid incomplete codes, and sorts symbols by length while preserving symbol order. It then iterates over canonical Huffman codes, creates `code` table entries, replicates entries across matching table indices, and creates subtables when codes exceed the root table width.

For `CODES`, entries represent code-length symbols. For `LENS` and `DISTS`, entries use the base and extra tables to encode literals, lengths, distances, end-of-block, table links, or invalid markers. On return, `*table` is advanced past used entries and `*bits` reports the actual root bits.

## Dependencies

The file depends on `zutil.h` for zlib internals and `inftrees.h` for `code`, `codetype`, and the `ENOUGH_*` table-space limits. It assumes all `lens[]` values are already in 0..15; callers in `inflate.c` and `infback.c` enforce format-level bounds.

## Integration Points

Dynamic deflate blocks call this builder three times: once for code-length codes, once for literal/length codes, and once for distance codes. Fixed-table generation also uses it when `BUILDFIXED` or `MAKEFIXED` is enabled.

## Risks

The table-space limits are tightly coupled to root bit choices in callers. Changing `lenbits` or `distbits` without recalculating `ENOUGH_LENS` and `ENOUGH_DISTS` can return `+1` or overwrite buffers if guard logic is wrong. Incomplete-code handling is intentionally permissive in limited cases, so validation changes can affect compatibility.

## Test/Build Signals

Signals include valid dynamic Huffman decompression, rejection of over-subscribed and missing end-of-block codes, successful fixed-table generation with `BUILDFIXED`, and tests that exercise maximum legal table usage near `ENOUGH_LENS` and `ENOUGH_DISTS`.
