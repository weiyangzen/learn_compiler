# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/fpu_control.h

## Purpose
defines floating-point control word types and initialization constants.

## Important APIs/Data Structures
- Key macros/constants defined here include: `_AARCH64_FPU_CONTROL_H`, `_FPU_GETCW(fpcr)`, `_FPU_SETCW(fpcr)`, `_FPU_GETFPSR(fpsr)`, `_FPU_SETFPSR(fpsr)`, `_FPU_RESERVED`, `_FPU_FPSR_RESERVED`, `_FPU_DEFAULT`, `_FPU_FPSR_DEFAULT`, `_FPU_FPCR_RM_MASK`, `_FPU_FPCR_MASK_IXE`, `_FPU_FPCR_MASK_UFE`, `_FPU_FPCR_MASK_OFE`, `_FPU_FPCR_MASK_DZE`, `_FPU_FPCR_MASK_IOE`, `_FPU_FPCR_IEEE`, `_FPU_FPSR_IEEE`.
- Direct include/build inputs visible in the file: `features.h`, `stdint.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture

## Dependencies
- Direct includes or make includes: `features.h`, `stdint.h`.
- Local code calls or references helper APIs such as `__GNUC_PREREQ`, `_FPU_GETCW`, `__builtin_aarch64_get_fpcr`, `_FPU_SETCW`, `__builtin_aarch64_set_fpcr`, `_FPU_GETFPSR`, `__builtin_aarch64_get_fpsr`, `_FPU_SETFPSR`, `__builtin_aarch64_set_fpsr`, `__volatile__`.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

