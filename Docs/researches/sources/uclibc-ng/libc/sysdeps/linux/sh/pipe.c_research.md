# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/pipe.c

## Purpose
This file adapts a generic libc syscall wrapper to an `sh` calling convention detail. It handles argument ordering or alignment differences for pipe or positioned I/O calls.

## Important APIs/Data Structures
- Functions: `pipe`.
- Aliases/visibility: `pipe`.

## Control Flow
The function issues the architecture-specific pipe syscall convention and copies returned file descriptors into the caller-provided array, translating negative kernel results through libc errno handling.

## Dependencies
Direct includes: `errno.h`, `unistd.h`, `syscall.h. External coupling: Linux syscall numbers and the uClibc INLINE_SYSCALL/PSEUDO` errno machinery.

## Integration Points
Compiled or included as part of the architecture sysdeps layer and consumed by higher-level generic libc code through weak aliases, hidden definitions, or public header inclusion.

## Risks
Syscall wrappers depend on exact argument order, 64-bit alignment, and errno translation for the target ABI.

## Test/Build Signals
Cross-compile the `sh` object and run focused libc syscall/API tests under target hardware or qemu where available.
