# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/__syscall_rt_sigaction.S

## Purpose
implements the Alpha rt_sigaction syscall wrapper glue.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `__syscall_rt_sigaction`, `$error`, `__syscall_sigreturn`, `__syscall_rt_sigreturn`.
- Direct include/build inputs visible in the file: `features.h`, `sys/syscall.h`, `sys/regdef.h`.

## Control Flow
- loads syscall arguments according to the architecture calling convention, enters the kernel trap path, and branches to error handling when the return value denotes failure

## Dependencies
- Direct includes or make includes: `features.h`, `sys/syscall.h`, `sys/regdef.h`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Feeds the Linux `alpha` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

