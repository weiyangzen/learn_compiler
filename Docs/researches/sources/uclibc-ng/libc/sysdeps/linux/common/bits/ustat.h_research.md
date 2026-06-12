# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/ustat.h
## Purpose
Defines the obsolete `ustat` filesystem accounting structure for compatibility.

## Important APIs/Data Structures
The core data structure is `struct ustat`, carrying free blocks, free inodes, and filesystem names.
Notable symbols/macros detected in this file:
- `ustat`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `sys/types.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- ABI tests should validate structure sizes, field offsets, and large-file variants against installed headers and kernel results.
