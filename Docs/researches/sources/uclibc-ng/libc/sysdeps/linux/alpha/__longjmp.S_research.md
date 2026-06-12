# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/__longjmp.S

## Purpose
restores a saved execution context for non-local jumps on the target architecture.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `__longjmp`.
- Key macros/constants defined here include: `a0`.
- Direct include/build inputs visible in the file: `jmpbuf-offsets.h`.

## Control Flow
- saves or restores callee-saved registers, stack/program counter state, and return values according to the target jump-buffer layout
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `jmpbuf-offsets.h`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Feeds the Linux `alpha` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

