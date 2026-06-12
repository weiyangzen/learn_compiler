# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/clone.S

## Purpose
implements the low-level clone system call wrapper and child-entry trampoline.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `__clone`, `clone`, `thread_start`.
- Key macros/constants defined here include: `_ERRNO_H`.
- Direct include/build inputs visible in the file: `sysdep.h`, `bits/errno.h`.

## Control Flow
- loads syscall arguments according to the architecture calling convention, enters the kernel trap path, and branches to error handling when the return value denotes failure
- After the main implementation, alias macros expose compatibility or public symbol names without duplicating the function body.
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `sysdep.h`, `bits/errno.h`.
- Error paths depend on libc errno storage and the architecture syscall-error convention.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

