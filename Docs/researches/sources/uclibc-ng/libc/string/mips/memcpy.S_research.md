# Research: sources/uclibc-ng/libc/string/mips/memcpy.S

## Purpose
MIPS highly tuned `memcpy` with overlap detection, prefetching, aligned/unaligned paths, and r6-specific unaligned helpers.

## Important APIs/Data Structures
Defines `MEMCPY_NAME memcpy`, `register aliases`, `L(label)` local-label macro, prefetch macros, chunk/unit macros, and hidden/builtin definitions for the exported symbol.

## Control Flow
It first detects overlapping ranges and jumps to `memmove` for that nonstandard but supported case. Then it handles tiny copies, aligns destination, chooses same-alignment or unaligned source paths, copies large 16-word chunks with optional prefetch/store-prep, then drains word and byte tails.

## Dependencies
Depends on MIPS assembler macros, ABI/ISA feature defines, `<sysdep.h>`-style entry support from the surrounding build, and optional `memmove` for overlap handling in memcpy.

## Integration Points
Provides the MIPS architecture override for libc `memcpy` and hidden builtin symbol visibility.

## Risks
MIPS ISA and ABI configuration branches are dense. Overlap redirection, prefetch/store hints, r6 unaligned loops, and small-copy branch tables can regress correctness on a single configuration if changed casually.

## Test/Build Signals
Build across supported MIPS ABI/ISA combinations, especially r6 and non-r6. Runtime tests should cover tiny copies, all alignments, large prefetching loops, tails, and overlap behavior for memcpy.
