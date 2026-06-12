# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/_vfork.S

## Purpose
Implements the c6x `vfork` entry point around the kernel syscall or clone-compatible sequence, preserving only the ABI-required state.

## Important APIs / Data Structures
Assembly/exported symbols: `__vfork. Key macros/constants: __ASSEMBLY__`, `CLONE_FLAGS`.

## Control Flow
The entry point issues the kernel `vfork` or clone-equivalent trap, returns differently in parent and child according to kernel result registers, and routes negative values to the libc syscall-error handler.

## Dependencies
Includes: `asm/errno.h`, `sys/syscall.h`, `linux/sched.h`, `asm/signal.h`.

## Integration Points
Exports or defines `__vfork` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the c6x port.

## Risks
The wrapper is thin over kernel ABI behavior, so argument width, stack alignment, and errno translation must be tested on the target architecture.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
