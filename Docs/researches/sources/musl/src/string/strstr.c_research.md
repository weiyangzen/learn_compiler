# Research: sources/musl/src/string/strstr.c

## Purpose

Implements the C/POSIX string or byte-memory routine `strstr`.

## Important APIs/Data Structures

Important macros/constants in this file include: `MAX`, `MIN`, `BITOP`.

## Control Flow

The search handles degenerate empty or one-character needles first, then uses short-needle special cases or a Two-Way style scan to skip across the haystack while preserving exact match semantics.

## Dependencies

Included headers: `<string.h>`, `<stdint.h>`.

Runtime/library helpers referenced include: `strchr`.

## Integration Points

This file integrates with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/strstr.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
