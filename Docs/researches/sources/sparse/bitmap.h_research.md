# Research: sources/sparse/bitmap.h

## Purpose
This header provides small inline bitmap helpers over `unsigned long` arrays.

## Important APIs/data structures
Macros define `BITS_IN_LONG`, `LONGS(x)`, and `DECLARE_BITMAP(name, x)`. Inline functions implement `test_bit`, `set_bit`, `clear_bit`, `test_and_set_bit`, and `test_and_clear_bit`.

## Control flow
Each helper computes the word offset and bit index, then reads or mutates the target word.

## Dependencies
It has no external includes in this file and relies on C integer operations.

## Integration points
Sparse modules can declare fixed-size bitmaps without pulling in a heavier bitset abstraction.

## Risks
`LONGS(x)` appears to round a bit count to a multiple of bits, not divide by `BITS_IN_LONG`, so callers must verify expected array sizing. Helpers do not bounds-check `nr`.

## Test/build signals
Compile use validates macro syntax. Runtime users must cover boundary bits and array sizing.
