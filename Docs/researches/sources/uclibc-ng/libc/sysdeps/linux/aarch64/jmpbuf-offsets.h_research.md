# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/jmpbuf-offsets.h

## Purpose
defines assembler-visible offsets into the target jump buffer.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `__attribute__`.
- Key macros/constants defined here include: `JB_X19`, `JB_X20`, `JB_X21`, `JB_X22`, `JB_X23`, `JB_X24`, `JB_X25`, `JB_X26`, `JB_X27`, `JB_X28`, `JB_X29`, `JB_LR`, `JB_SP`, `JB_D8`, `JB_D9`, `JB_D10`, `JB_D11`, `JB_D12`.
- Direct include/build inputs visible in the file: `setjmp.h`, `stdint.h`, `sysdep.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture

## Dependencies
- Direct includes or make includes: `setjmp.h`, `stdint.h`, `sysdep.h`.
- Local code calls or references helper APIs such as `_jmpbuf_sp`, `JB_FRAME_ADDRESS`.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

