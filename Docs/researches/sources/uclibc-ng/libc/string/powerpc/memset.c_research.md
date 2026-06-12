# Research: sources/uclibc-ng/libc/string/powerpc/memset.c

## Purpose
PowerPC-tuned C implementation of `memset` that expands a byte value to a machine word and stores in 8-byte chunks.

## Important APIs/Data Structures
`void *memset(void *to, int c, size_t n)`; inline `expand_byte_word` using `rlwimi`; chunk/rem counters; `libc_hidden_def(memset)`.

## Control Flow
The fill byte is replicated across a word, destination alignment is fixed with byte stores, then two word stores per chunk are emitted, followed by 4-byte and byte tails.

## Dependencies
Depends on `<string.h>` for declarations and uClibc hidden-symbol macros. The inline assembly in `memset` depends on a PowerPC compiler/assembler.

## Integration Points
Overrides the generic libc `memset` path for PowerPC targets while still being C code compiled through the normal string build.

## Risks
Comments warn that these routines are tuned against generated assembler and cache instructions were deliberately avoided because MPC8xx cache behavior can be buggy. Strict-aliasing, alignment, and compiler code generation changes are the main maintenance risks.

## Test/Build Signals
Build with the PowerPC target and inspect generated assembly for intended pre-increment/word-copy patterns. Runtime tests should cover all alignments, short lengths, long lengths, and overlap for `memmove`.
