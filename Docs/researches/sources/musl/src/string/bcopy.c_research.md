# Research: sources/musl/src/string/bcopy.c

## Purpose

implements legacy bcopy as an overlap-safe memmove-style copy.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `bcopy()`.

Important macros/constants in this file include: `_BSD_SOURCE`.

## Control Flow

The routine walks byte or word ranges, with direction chosen for overlap where relevant, and returns either the original destination, the first/last match, or the comparison difference. Optimized paths depend on alignment and length thresholds.

## Dependencies

Included headers: `<string.h>`, `<strings.h>`.

Runtime/library helpers referenced include: `memmove`.

## Integration Points

Symbols such as `bcopy` integrate this file with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/bcopy.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
