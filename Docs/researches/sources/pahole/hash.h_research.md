# Research: sources/pahole/hash.h

## Purpose
`hash.h` provides a compact integer hashing helper derived from Linux kernel-style multiplicative hashing. In this subset it contains only a 64-bit hash routine.

## Important APIs/Data Structures
- `hash_64(uint64_t val, unsigned int bits)` multiplies `val` by a golden-ratio-derived 64-bit constant and returns the high `bits` bits.
- The include guard `_LINUX_HASH_H` signals compatibility with Linux-style utility headers.

## Control Flow
The function is a single inline expression: multiply the input by `11400714819323198485LLU`, then right-shift by `64 - bits`.

## Dependencies
It includes `<stdint.h>` for `uint64_t`.

## Integration Points
This header is suitable for hash-table index calculation where callers choose the number of output bits to match a power-of-two bucket count.

## Risks
There is no validation that `bits` is between 1 and 64. Passing `bits == 0` or values greater than 64 can produce undefined or invalid shifts. The routine is not cryptographic and should only be used for distribution in internal hash tables.

## Test/Build Signals
Build only needs a C compiler with `stdint.h`. Tests should check deterministic output for representative values and enforce caller-side constraints for the `bits` argument.
