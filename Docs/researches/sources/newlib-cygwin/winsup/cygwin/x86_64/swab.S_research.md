# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/swab.S

## Purpose
Implements x86_64 `swab`, copying bytes from source to destination while swapping adjacent byte pairs.

## Important APIs/data structures
Exports `swab` via `ENTRY3`; uses `lodsw`, byte rotate/exchange, `stosw`, and the `LOAD_SWAP_STORE_WORD` unroll macro.

## Control flow
Swaps source/destination registers to match API order, clears direction, converts byte count to word count, handles 1-7 leading words, then processes the remainder eight 16-bit words at a time; odd trailing bytes are ignored.

## Dependencies
Depends on `<machine/asm.h>` and x86_64 string instructions.

## Integration points
Provides libc byte-swap copy behavior for applications and tests.

## Risks
Overlapping ranges can behave unexpectedly, and the direction flag must remain clear after return.

## Test/build signals
Build signal is assembly/link success; runtime signal is `swab` tests for even and odd byte counts.
