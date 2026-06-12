# Research: sources/musl/src/string/index.c

## Purpose

Implements the C/POSIX string or byte-memory routine `index`.

## Important APIs/Data Structures

Important macros/constants in this file include: `_BSD_SOURCE`.

## Control Flow

The routine scans NUL-terminated strings or bounded prefixes, applies delimiter/comparison/copy rules, and returns the pointer, length, or comparison result required by the C/POSIX interface.

## Dependencies

Included headers: `<string.h>`, `<strings.h>`.

Runtime/library helpers referenced include: `strchr`.

## Integration Points

This file integrates with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/index.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
