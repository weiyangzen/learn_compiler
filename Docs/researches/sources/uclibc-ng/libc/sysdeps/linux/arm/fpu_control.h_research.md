# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/fpu_control.h

## Purpose
Declares ARM floating-point control-word types and macros used by libc floating-point environment setup code.

## Important APIs / Data Structures
Key macros/constants: `_FPU_CONTROL_H`, `_FPU_RESERVED`, `_FPU_DEFAULT`, `_FPU_GETCW`, `_FPU_SETCW`, `_FPU_MASK_IM`, `_FPU_MASK_ZM`, `_FPU_MASK_OM`, `_FPU_MASK_UM`, `_FPU_MASK_PM`, `_FPU_MASK_NZCV`, `_FPU_MASK_RM`, `_FPU_MASK_EXCEPT`, `_FPU_IEEE`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Integrated as an architecture-specific support file in the arm sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
Main risk is architecture drift: compiler, kernel, or loader ABI changes can invalidate assumptions that are not checked on non-target hosts.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
