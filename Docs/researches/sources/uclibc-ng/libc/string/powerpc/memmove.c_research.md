# Research: sources/uclibc-ng/libc/string/powerpc/memmove.c

## Purpose
PowerPC-tuned overlap-safe `memmove` that delegates non-overlapping/forward-safe cases to `memcpy` and copies backward otherwise.

## Important APIs/Data Structures
`void *memmove(void *to, const void *from, size_t n)`; reverse byte cursors; word temporaries for two-word chunks; `libc_hidden_def(memmove)`.

## Control Flow
If source is at or after destination it calls `memcpy`. Otherwise it starts at the end of both ranges, aligns with reverse byte copies, moves two words per loop, and finishes with 4-byte and byte tails.

## Dependencies
Depends on `<string.h>` for declarations and uClibc hidden-symbol macros. The inline assembly in `memset` depends on a PowerPC compiler/assembler.

## Integration Points
Overrides the generic libc `memmove` path for PowerPC targets while still being C code compiled through the normal string build.

## Risks
Comments warn that these routines are tuned against generated assembler and cache instructions were deliberately avoided because MPC8xx cache behavior can be buggy. Strict-aliasing, alignment, and compiler code generation changes are the main maintenance risks.

## Test/Build Signals
Build with the PowerPC target and inspect generated assembly for intended pre-increment/word-copy patterns. Runtime tests should cover all alignments, short lengths, long lengths, and overlap for `memmove`.
