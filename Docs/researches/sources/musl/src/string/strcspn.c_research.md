# Research: sources/musl/src/string/strcspn.c

## Purpose

computes the prefix length containing no reject characters.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `strcspn()`.

Important macros/constants in this file include: `BITOP`.

## Control Flow

The routine scans NUL-terminated strings or bounded prefixes, applies delimiter/comparison/copy rules, and returns the pointer, length, or comparison result required by the C/POSIX interface.

## Dependencies

Included headers: `<string.h>`.

Runtime/library helpers referenced include: `memset`.

## Integration Points

Symbols such as `strcspn` integrate this file with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/strcspn.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
