# Research: sources/musl/src/string/strndup.c

## Purpose

duplicates at most n bytes from a string and NUL-terminates the result.

## Important APIs/Data Structures

The file is a compact wrapper with its main API expressed by the filename and the libc symbol it defines; it relies on included declarations rather than declaring new structures.

## Control Flow

The routine scans NUL-terminated strings or bounded prefixes, applies delimiter/comparison/copy rules, and returns the pointer, length, or comparison result required by the C/POSIX interface.

## Dependencies

Included headers: `<stdlib.h>`, `<string.h>`.

Runtime/library helpers referenced include: `malloc`, `memcpy`.

## Integration Points

This file integrates with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/strndup.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
