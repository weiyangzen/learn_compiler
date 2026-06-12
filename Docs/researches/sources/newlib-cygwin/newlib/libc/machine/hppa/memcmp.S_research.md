# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/memcmp.S

## Purpose
Implements HPPA `memcmp` with alignment-aware word comparison and byte fallback.

## Important APIs/Data Structures
Exports `memcmp`. It uses HPPA argument registers for the two buffers and count, temporary registers for aligned words, masks, shifts, and byte extraction.

## Control Flow
The function handles nonpositive count as equality, short-circuits identical pointers and NULL-like cases, checks mutual alignment, masks pre-start bytes, compares words when possible, and falls back to byte extraction or shifted unaligned word assembly to return the first unsigned-byte difference.

## Dependencies
Depends on `DEFS.h`, HPPA word load, extract/deposit, shift-control (`mtctl`), and branch-nullification semantics.

## Integration Points
Built as the HPPA libc `memcmp` override and used by generic libc/application code.

## Risks
Risks include unusual NULL handling not required by ISO C, alignment masking, off-by-one count decrements, endian/byte extraction assumptions, and reading beyond requested bytes in optimized paths.

## Test/Build Signals
Test count 0, equal and unequal buffers, all alignments, lengths 1-8 and large lengths, high-bit bytes, and compare against a generic byte implementation.
