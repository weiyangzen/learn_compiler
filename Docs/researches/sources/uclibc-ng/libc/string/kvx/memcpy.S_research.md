# Research: sources/uclibc-ng/libc/string/kvx/memcpy.S

## Purpose
KVX optimized `memcpy` using wide loads/stores, loop hardware, and staged tail handling.

## Important APIs/Data Structures
Exports `memcpy via ENTRY(memcpy) and libc_hidden_def(memcpy). It uses KVX registers $r0 destination`, `$r1 source`, `$r2` length, and multiple vector/wide temporary registers.

## Control Flow
Zero length returns. Large copies use a streaming loop with 256-byte style blocks, followed by 32-byte chunks and conditional 16/8/4/2/1-byte tails.

## Dependencies
Depends on `<sysdep.h>` for `ENTRY`/`END`/hidden macros and on the KVX assembler instruction set including conditional branches/stores and `loopdo`.

## Integration Points
Selected as the KVX architecture override for libc `memcpy` by the string build.

## Risks
The main risks are architecture-specific alignment assumptions, conditional tail-store masks, and ensuring the non-overlap precondition for `memcpy` is not accidentally relied on for overlapping buffers.

## Test/Build Signals
Assemble with a KVX toolchain and run `memcpy` tests over zero lengths, every low-bit alignment combination, large multiples of 32/256, and all tail sizes.
