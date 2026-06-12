# Research: sources/nasm/zlib/inftrees.h

## Purpose

`inftrees.h` defines the internal Huffman decode table format and declares the table builder used by inflate.

## Important APIs/Data Structures

- `code` is a compact four-byte table entry with `op`, `bits`, and `val`.
- `op` encodes whether an entry is a literal, table link, length/distance with extra bits, end-of-block, or invalid code.
- `ENOUGH_LENS`, `ENOUGH_DISTS`, and `ENOUGH` size the maximum decode table storage required by zlib's chosen root table bits.
- `codetype` distinguishes `CODES`, `LENS`, and `DISTS` table construction.
- `inflate_table()` is declared as the internal builder.

## Control Flow

The header has no runtime flow, but its `op` encoding directly drives the decode loops in `inflate.c`, `infback.c`, and `inffast.c`. Callers index a root table, optionally follow a subtable link, then interpret the final entry as literal output, length/distance base plus extra bits, end-of-block, or invalid data.

## Dependencies

The header depends on zlib configuration macros such as `FAR` and `ZLIB_INTERNAL` being available from earlier includes. It is paired with `inftrees.c` for construction and with `inflate.h` for embedded table storage.

## Integration Points

All inflate implementations share this table contract. `struct inflate_state` embeds `code codes[ENOUGH]` and stores `lencode`/`distcode` pointers into that array or into fixed tables.

## Risks

The `ENOUGH_*` constants are derived from specific root table sizes. The comments warn that changing root bits in `inflate.c` or `infback.c` requires recalculating these constants. The compact `op` bit encoding is performance-sensitive and widely assumed, so incompatible reinterpretation would break every decoder.

## Test/Build Signals

Compile signals include no size or type mismatches in table users. Runtime signals include successful dynamic-table decoding, fixed-table decoding, invalid-code detection, and stress cases that approach maximum table allocation.
