# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/memset.S

## Purpose
Implements HPPA `memset` using byte stores for small counts and word/quad stores for larger fills.

## Important APIs/Data Structures
Exports `memset`. Uses `arg0` destination, `arg1` fill byte, `arg2` count, `ret0` return, and `r31` as a temporary end pointer.

## Control Flow
For small counts it loops byte stores. For larger counts it replicates the fill byte across a word, uses `stbys` to fill unaligned leading/trailing bytes safely, then fills aligned words and 16-byte groups.

## Dependencies
Depends on `DEFS.h`, HPPA deposit instructions, `stbys` variants, and branch delay slots.

## Integration Points
Built as HPPA libc `memset` through the make fragment.

## Risks
Risks include protected-region edge cases around `stbys`, zero/nonpositive count handling, fill-byte replication, and exact tail-store address arithmetic.

## Test/Build Signals
Tests should cover zero length, counts 1-20, all destination alignments, large lengths, high-bit fill values, and returned pointer equality.
