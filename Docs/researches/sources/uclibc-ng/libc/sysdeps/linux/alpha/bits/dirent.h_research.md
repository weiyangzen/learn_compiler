# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/dirent.h

## Purpose
defines target-specific directory entry layouts or compatibility selectors.

## Important APIs/Data Structures
- Key macros/constants defined here include: `_BITS_DIRENT_H`, `d_fileno`, `_DIRENT_HAVE_D_RECLEN`, `_DIRENT_HAVE_D_OFF`, `_DIRENT_HAVE_D_TYPE`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture
- Consumers do not execute this file directly; compile-time conditionals choose the definitions that downstream C and assembly code sees.

## Dependencies
- The implementation has minimal explicit dependencies beyond the standard types and ABI contracts implied by its installed headers.

## Integration Points
- Feeds the Linux `alpha` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

