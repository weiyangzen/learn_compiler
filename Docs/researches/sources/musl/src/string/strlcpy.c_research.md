# Research: sources/musl/src/string/strlcpy.c

## Purpose

copies to a bounded destination while reporting the source length.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `strlcpy()`.

Important macros/constants in this file include: `_BSD_SOURCE`, `ALIGN`, `ONES`, `HIGHS`, `HASZERO`.

## Control Flow

The routine scans NUL-terminated strings or bounded prefixes, applies delimiter/comparison/copy rules, and returns the pointer, length, or comparison result required by the C/POSIX interface.

## Dependencies

Included headers: `<string.h>`, `<stdint.h>`, `<limits.h>`.

Runtime/library helpers referenced include: `strlen`.

Behavior depends on conditional compilation paths.

## Integration Points

Symbols such as `strlcpy` integrate this file with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/strlcpy.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
