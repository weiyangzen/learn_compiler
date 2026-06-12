# Research: sources/sparse/utils.c

## Purpose
Provides small allocation-backed utility routines for hexadecimal digit conversion, memory duplication, string duplication, and formatted string allocation.

## Important APIs/Data Structures
Exports `hexval()`, `xmemdup()`, `xstrdup()`, `xvasprintf()`, and `xasprintf()`. Allocation goes through Sparse's `__alloc_bytes()` arena helper.

## Control Flow
Callers request conversion or allocation; duplication routines allocate exact-sized memory and copy; formatted allocation first computes required length with `vsnprintf(NULL, 0, ...)`, allocates, then formats into the allocated buffer.

## Dependencies
Includes `utils.h`, `allocate.h`, `<string.h>`, `<stdarg.h>`, and `<stdio.h>`.

## Integration Points
Used throughout tokenizer/parser/support code where Sparse wants arena-managed strings instead of libc-owned allocations.

## Risks
`hexval()` returns 256 for non-hex input rather than failing. `xvasprintf()` assumes `vsnprintf` succeeds; negative returns would produce an invalid allocation size after `+ 1`.

## Test/Build Signals
Build coverage and any parsing/tokenization path that duplicates tokens or emits formatted strings exercise these helpers.
