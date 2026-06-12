# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/syscall.c

## Purpose
Provides the variadic/raw `syscall` entry point for c6x, marshalling arguments into the architecture syscall convention and normalizing errno returns.

## Important APIs / Data Structures
C entry points or helpers: `syscall`.

## Control Flow
The wrapper pulls the syscall number and variable arguments from the C calling convention, moves them into kernel-prescribed registers, traps, then converts negative kernel error returns into `errno` and `-1`.

## Dependencies
Includes: `features.h`, `errno.h`, `sys/types.h`, `sys/syscall.h`, `unistd.h`, `stdarg.h`.

## Integration Points
Exports or defines `syscall` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the c6x port.

## Risks
Syscall register ordering and negative-error detection are ABI-critical; a one-register mismatch can silently corrupt every wrapper using these macros.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
