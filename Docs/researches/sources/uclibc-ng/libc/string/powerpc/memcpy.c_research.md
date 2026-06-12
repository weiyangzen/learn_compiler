# Research: sources/uclibc-ng/libc/string/powerpc/memcpy.c

## Purpose
PowerPC-tuned C implementation of `memcpy` that uses compiler-friendly pre-increment addressing and 8-byte chunk copies.

## Important APIs/Data Structures
`void *memcpy(void *to, const void *from, size_t len)`; local `unsigned long` chunk/rem variables; byte cursors adjusted backward by four bytes to fit PPC pre-increment style; `libc_hidden_def(memcpy)`.

## Control Flow
The function computes 8-byte chunks, aligns the destination with byte copies when needed, copies two words per chunk, handles a 4-byte tail, then copies remaining bytes. It returns the original destination.

## Dependencies
Depends on `<string.h>` for declarations and uClibc hidden-symbol macros. The inline assembly in `memset` depends on a PowerPC compiler/assembler.

## Integration Points
Overrides the generic libc `memcpy` path for PowerPC targets while still being C code compiled through the normal string build.

## Risks
Comments warn that these routines are tuned against generated assembler and cache instructions were deliberately avoided because MPC8xx cache behavior can be buggy. Strict-aliasing, alignment, and compiler code generation changes are the main maintenance risks.

## Test/Build Signals
Build with the PowerPC target and inspect generated assembly for intended pre-increment/word-copy patterns. Runtime tests should cover all alignments, short lengths, long lengths, and overlap for `memmove`.
