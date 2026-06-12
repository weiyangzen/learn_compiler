# Research: sources/uclibc-ng/libc/string/mips/memset.S

## Purpose
MIPS highly tuned `memset` with fill-byte smearing, alignment setup, prefetching, and large chunk stores.

## Important APIs/Data Structures
Defines `MEMSET_NAME memset`, `L(label)`, prefetch macros, unit helpers, and hidden/builtin definitions. It uses MIPS argument registers for destination, value, and length.

## Control Flow
Small sizes branch to byte stores. Nonzero fill values are smeared across a word, destination is aligned, then large 16-word and 32-byte chunks are stored with optional prefetching before word and byte tails.

## Dependencies
Depends on MIPS assembler macros, ABI/ISA feature defines, `<sysdep.h>`-style entry support from the surrounding build, and optional `memmove` for overlap handling in memcpy.

## Integration Points
Provides the MIPS architecture override for libc `memset` and hidden builtin symbol visibility.

## Risks
The fill smearing, architecture-width conditionals, prefetch hints, and jump-table alignment path are sensitive to ABI and assembler mode.

## Test/Build Signals
Build across supported MIPS ABI/ISA combinations, especially r6 and non-r6. Runtime tests should cover tiny copies, all alignments, large prefetching loops, tails, and overlap behavior for memcpy.
