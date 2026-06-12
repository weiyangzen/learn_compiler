# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/bits/hwcap.h

## Purpose
defines hardware capability bit names exposed by the kernel auxiliary vector.

## Important APIs/Data Structures
- Key macros/constants defined here include: `HWCAP_FP`, `HWCAP_ASIMD`, `HWCAP_EVTSTRM`, `HWCAP_AES`, `HWCAP_PMULL`, `HWCAP_SHA1`, `HWCAP_SHA2`, `HWCAP_CRC32`, `HWCAP_ATOMICS`, `HWCAP_FPHP`, `HWCAP_ASIMDHP`, `HWCAP_CPUID`, `HWCAP_ASIMDRDM`, `HWCAP_JSCVT`, `HWCAP_FCMA`, `HWCAP_LRCPC`, `HWCAP_DCPOP`, `HWCAP_SHA3`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture
- Consumers do not execute this file directly; compile-time conditionals choose the definitions that downstream C and assembly code sees.

## Dependencies
- The implementation has minimal explicit dependencies beyond the standard types and ABI contracts implied by its installed headers.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

