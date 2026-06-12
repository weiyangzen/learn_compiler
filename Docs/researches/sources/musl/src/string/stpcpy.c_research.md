# Research: sources/musl/src/string/stpcpy.c

## Purpose

Implements the C/POSIX string or byte-memory routine `stpcpy`.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `stpcpy()`.

Important macros/constants in this file include: `ALIGN`, `ONES`, `HIGHS`, `HASZERO`.

## Control Flow

The routine iterates over wchar_t elements, applying the same copy, compare, length, search, or tokenization semantics as the narrow-character equivalent.

## Dependencies

Included headers: `<string.h>`, `<stdint.h>`, `<limits.h>`.

Behavior depends on weak aliases for public or compatibility symbols, conditional compilation paths.

## Integration Points

Symbols such as `stpcpy` integrate this file with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/stpcpy.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
