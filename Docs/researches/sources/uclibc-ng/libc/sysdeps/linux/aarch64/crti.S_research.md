# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/crti.S

## Purpose
provides prologue fragments for init/fini sections in C runtime startup.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `_init`, `_fini`.
- Direct include/build inputs visible in the file: `libc-symbols.h`.

## Control Flow
- contributes fixed startup or init/fini section code that the linker combines into the final runtime entry sequence

## Dependencies
- Direct includes or make includes: `libc-symbols.h`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

