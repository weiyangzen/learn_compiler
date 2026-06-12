# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/syscalls.h
## Purpose
Bridges public `<sys/syscall.h>` to the generic syscall macro layer for this common Linux sysdeps directory.

## Important APIs/Data Structures
It includes the common definitions and relies on architecture headers to provide syscall numbers and the low-level invocation primitive.

## Control Flow
The file is consumed by preprocessing: linear definitions select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- No direct include dependencies are visible in this source; it is driven by macro inclusion context.

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
