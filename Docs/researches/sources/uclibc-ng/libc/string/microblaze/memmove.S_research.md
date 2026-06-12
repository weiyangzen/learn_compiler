# Research: sources/uclibc-ng/libc/string/microblaze/memmove.S

## Purpose
MicroBlaze optimized `memmove` with a backward-copy path for overlapping ranges and delegation to `memcpy` when forward copying is safe.

## Important APIs/Data Structures
Exports `memmove with .globl`, `.type`, `.ent`, `.size`, `and libc_hidden_def(memmove). It uses MicroBlaze registers r5 destination`, `r6 source`, `and r7` count plus temporaries for alignment and shifted unaligned words.

## Control Flow
It compares destination and source; if destination is not after source it branches to hidden `memcpy`. Otherwise it starts from the end, aligns backward, copies blocks/words in descending order, and finishes byte tails.

## Dependencies
Depends on MicroBlaze assembler syntax and hidden-target macros; `memmove` depends on `HIDDEN_JUMPTARGET(memcpy)` for the safe forward path.

## Integration Points
Selected by the MicroBlaze string makefile as the architecture-specific `memmove` implementation.

## Risks
The risks are delay-slot correctness, manual unaligned word reconstruction for byte offsets 1/2/3, and overlap direction decisions for memmove.

## Test/Build Signals
Build with a MicroBlaze toolchain and test `memmove` over all alignments, block-size boundaries, byte tails, and overlap cases for memmove.
