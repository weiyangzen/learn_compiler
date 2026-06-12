# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/vfork.S

## Purpose
Implements the arm `vfork` entry point around the kernel syscall or clone-compatible sequence, preserving only the ABI-required state.

## Important APIs / Data Structures
Assembly/exported symbols: `__vfork`, `vfork. Key macros/constants: _ERRNO_H. Kernel syscall references: fork`, `vfork`.

## Control Flow
The entry point issues the kernel `vfork` or clone-equivalent trap, returns differently in parent and child according to kernel result registers, and routes negative values to the libc syscall-error handler.

## Dependencies
Includes: `features.h`, `bits/arm_asm.h`, `bits/arm_bx.h`, `bits/errno.h`, `sys/syscall.h. Depends on Linux syscall numbers/semantics for fork`, `vfork`.

## Integration Points
Exports or defines `__vfork`, `vfork` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the arm port.

## Risks
The wrapper is thin over kernel ABI behavior, so argument width, stack alignment, and errno translation must be tested on the target architecture.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
