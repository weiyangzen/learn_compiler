# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/__syscall_error.c

## Purpose
Stores the HPPA libc syscall error slow path, translating negative kernel return values into errno and -1 results. The source is 19 lines / 445 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- C functions/prototypes: `__syscall_error`.

## Control Flow
Syscall stubs branch here after detecting an error return. The function negates or decodes the kernel error, writes errno, and returns the conventional -1 value.

## Dependencies
- Includes: `<errno.h>`, `<features.h>`.
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..

## Integration Points
- Compiled into the architecture-specific libc object set and reached through standard libc symbols or internal low-level hooks.
- Integrates with generated syscall wrappers throughout libc.

## Risks
- Incorrect syscall numbering, argument placement, or error-range checks will affect many libc wrappers at once.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Runtime signal: call known-success and known-failing syscalls and confirm return values and errno translation.
