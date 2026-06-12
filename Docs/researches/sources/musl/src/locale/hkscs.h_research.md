# Research: sources/musl/src/locale/hkscs.h

## Purpose

`hkscs.h` is an initializer body for the Big5-HKSCS extension data consumed by the `BIG5` input branch in `iconv.c`. It supplies Unicode mappings for Big5 byte ranges outside the main `big5` table and also contains packed high-bit metadata for mappings that need values beyond the low 16 bits.

It is included as:

```c
static const unsigned short hkscs[] = {
#include "hkscs.h"
};
```

## Important APIs/Data Structures

- `hkscs[]`: flat `unsigned short` table.
- Low mapping area: indexed by `c * 157 + d` after Big5-HKSCS lead/trail normalization.
- Packed high-bit area: starts at offset `4867`; each word stores bit flags for 16 low-area entries.
- Special surrogate-like marker range: mappings with `c / 256 == 0xdc` signal one of a few HKSCS decomposed Unicode pairs that `iconv.c` handles with a hard-coded UTF-8 string.

## Control Flow

The table is used only in the `BIG5` source decoding branch when the lead byte falls outside the standard Big5 table range.

1. `iconv()` reads a two-byte Big5 sequence and validates the trail byte.
2. It normalizes the trail byte into a `0..156` column.
3. For standard `0xa1..0xf9` lead bytes, it uses the separate `big5` table.
4. For HKSCS extension ranges, it normalizes the lead byte into an extension row and calculates `c * 157 + d`.
5. It reads the low 16-bit mapping from `hkscs[index]`.
6. It reads one packed bit from `hkscs[4867 + index / 16]` and shifts that bit into bit 17 of the result.
7. If the mapping is in the `0xdcxx` marker range, `iconv.c` emits a hard-coded Unicode pair by recursively converting a UTF-8 literal to the requested output encoding.
8. A zero mapping reports `EILSEQ`.

## Dependencies

- Included only by `iconv.c` in this subset.
- Depends on `BIG5` branch indexing and on the magic packed-bit offset `4867`.
- Works alongside the separate `big5` table declared in `iconv.c`, which is not part of this work item.
- Uses `iconv()` itself for the special two-code-point HKSCS mappings, so the table can trigger recursive conversion through a synthesized UTF-8 source descriptor.

## Integration Points

- Reached through aliases `big5`, `bigfive`, `cp950`, and `big5hkscs` in `iconv.c`'s `charmaps`.
- Supports Big5-HKSCS decode behavior while keeping the public charmap name grouped under `BIG5`.
- Special pair mappings integrate with all output encodings because the recursive call converts the hard-coded UTF-8 sequence into the caller's target encoding.

## Risks

- The offset `4867` is implicit table layout knowledge; changing table length or packing without changing `iconv.c` would corrupt high-bit reconstruction.
- The table stores a mix of direct mapping data and packed metadata in one array, which is compact but fragile.
- Special marker values in the `0xdcxx` range are not Unicode scalar outputs themselves; mishandling them would emit invalid surrogate-area code points or lose decomposed pairs.
- Recursive `iconv()` for pair mappings relies on enough output space and on correct substitution count propagation.
- Manual numeric edits are difficult to audit without known Big5-HKSCS mapping vectors.

## Test/Build Signals

- Building `iconv.c` checks that `hkscs.h` is syntactically valid as an `unsigned short` initializer.
- Functional tests should include a standard Big5 mapping, an HKSCS extension mapping with no high bit, one with the packed high bit set, one special decomposed pair marker, an unmapped extension sequence, and truncated two-byte input.
- Output-space tests should cover the special pair path returning `E2BIG` when the converted pair does not fit.
