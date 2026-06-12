# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/memchr.S

## Purpose
Optimized x86_64 implementation of libc `memchr`.

## Important APIs/data structures
Exports `memchr` via `ENTRY3`; input registers follow the ABI with buffer in `%rdi`, search byte in `%rsi`, and length in `%rdx`, returning pointer or NULL in `%rax`.

## Control flow
Replicates the target byte across a word, computes buffer end, handles misalignment by masking unwanted bytes, loops over 8-byte words using zero-byte detection, locates matches with `bsf`, and verifies the match is inside the length.

## Dependencies
Depends on `<machine/asm.h>`, x86_64 integer instructions, and ABI conventions.

## Integration points
Provides libc `memchr` for application and runtime code.

## Risks
The misaligned path reads the containing aligned word and relies on accessible memory around the first byte; boundary checks must prevent returning beyond length.

## Test/build signals
Build assembles into libc; runtime signals include string/memory tests and broad libc use.
