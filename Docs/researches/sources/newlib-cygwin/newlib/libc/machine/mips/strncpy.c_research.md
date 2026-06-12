# Research: sources/newlib-cygwin/newlib/libc/machine/mips/strncpy.c

## Purpose

`strncpy.c` implements MIPS-targeted `strncpy`, including an optimized unrolled path and a compact fallback for size-oriented or unsupported compiler modes.

## Important APIs and Data Structures

The exported API is `char *strncpy(char *, const char *, size_t)`. Important local types are `word_type`, `si_type`, and `hi_type` using GCC machine modes, plus `UNROLL_FACTOR` controlling two- or four-byte copy chunks and word-sized zero-fill.

## Control Flow

The fallback copies bytes until `count` is exhausted or a NUL is found, then pads with NUL bytes. The optimized path first aligns the source to avoid unsafe read-ahead, copies two or four bytes per loop with per-byte NUL checks, and after a NUL uses byte, halfword, word, and doubleword stores to zero-fill the remaining destination.

## Dependencies

It depends on `<string.h>`, `<stddef.h>`, `<stdlib.h>`, `<stdint.h>`, GCC version and attributes, `__mips64`, `__mips16`, and size optimization macros.

## Integration Points

This file is selected by MIPS `Makefile.inc` as the target libc `strncpy`, preserving standard padding semantics while reducing loop overhead.

## Risks

The optimized path deliberately reads ahead within the unroll factor only after aligning the source. If that guard is changed, strings ending near invalid memory could fault. Zero-fill alignment casts also require careful aliasing behavior.

## Test and Build Signals

Build signals include compilation with old-GCC fallback, MIPS16 fallback, and optimized GCC paths. Runtime tests should cover count zero, no NUL within count, early NUL with long padding, unaligned source and destination, and both unroll factors.
