# Research: sources/musl/src/string/bcmp.c

## Purpose

implements legacy bcmp as a byte comparison wrapper over memcmp semantics.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `bcmp()`.

Important macros/constants in this file include: `_BSD_SOURCE`.

## Control Flow

The routine iterates over wchar_t elements, applying the same copy, compare, length, search, or tokenization semantics as the narrow-character equivalent.

## Dependencies

Included headers: `<string.h>`, `<strings.h>`.

## Integration Points

Symbols such as `bcmp` integrate this file with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/bcmp.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
