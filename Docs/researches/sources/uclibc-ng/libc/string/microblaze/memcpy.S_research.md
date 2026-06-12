# Research: sources/uclibc-ng/libc/string/microblaze/memcpy.S

## Purpose
MicroBlaze optimized ascending `memcpy` using destination alignment, 32-byte block copies, word copies, and byte tails.

## Important APIs/Data Structures
Exports `memcpy with .globl`, `.type`, `.ent`, `.size`, `and libc_hidden_def(memcpy). It uses MicroBlaze registers r5 destination`, `r6 source`, `and r7` count plus temporaries for alignment and shifted unaligned words.

## Control Flow
The code aligns destination, chooses aligned or source-offset-specific unaligned block paths for 32-byte chunks, then word-copy and byte-copy tails before returning the original destination.

## Dependencies
Depends on MicroBlaze assembler syntax and hidden-target macros; `memmove` depends on `HIDDEN_JUMPTARGET(memcpy)` for the safe forward path.

## Integration Points
Selected by the MicroBlaze string makefile as the architecture-specific `memcpy` implementation.

## Risks
The risks are delay-slot correctness, manual unaligned word reconstruction for byte offsets 1/2/3, and overlap direction decisions for memmove.

## Test/Build Signals
Build with a MicroBlaze toolchain and test `memcpy` over all alignments, block-size boundaries, byte tails, and overlap cases for memmove.
