# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/memset.S

## Purpose
Implements FT32 `memset` using the architecture block-fill instruction with chunking.

## Important APIs/Data Structures
Exports `memset`. Arguments are destination `$r0`, byte value `$r1`, length `$r2`; `$r3` holds chunk limit `32764`.

## Control Flow
Large fills call `memset.b` for `32764` bytes, advance destination, reduce length, and loop. The final path fills the remaining bytes and returns.

## Dependencies
Depends on FT32 `memset.b` instruction and assembler syntax.

## Integration Points
Built as the FT32 libc `memset` override through `Makefile.inc`.

## Risks
Like `memcpy`, advancing `$r0` raises return-value risk unless the target convention or instruction behavior accounts for it. Fill-byte masking is delegated to `memset.b`.

## Test/Build Signals
Tests should cover zero length, small/large lengths, all byte values, exact chunk boundaries, and returned pointer semantics.
