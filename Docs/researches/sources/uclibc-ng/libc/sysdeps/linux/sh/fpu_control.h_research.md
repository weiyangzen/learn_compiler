# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/fpu_control.h

## Purpose
This file defines the `sh` floating-point environment/control ABI used by `<fenv.h>` or low-level FPU setup. It maps C library exception masks, rounding modes, environment types, or FPSCR storage to the processor representation expected by compiler-generated code and kernel signal state.

## Important APIs/Data Structures
- Macros/constants: `_FPU_CONTROL_H`, `_FPU_RESERVED`, `_FPU_DEFAULT`, `_FPU_GETCW`, `_FPU_SETCW`, `_FPU_MASK_VM`, `_FPU_MASK_ZM`, `_FPU_MASK_OM`, `_FPU_MASK_UM`, `_FPU_MASK_IM`, `_FPU_RC_NEAREST`, `_FPU_RC_ZERO`, `_FPU_IEEE`.
- Typedefs: `fpu_control_t`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `features.h`. External coupling: the Linux user ABI and the surrounding uClibc-ng sysdeps build.

## Integration Points
Compiled or included as part of the architecture sysdeps layer and consumed by higher-level generic libc code through weak aliases, hidden definitions, or public header inclusion.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sh` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
