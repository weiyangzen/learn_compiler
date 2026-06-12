# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/fpu_control.h

## Purpose
Defines floating-point environment, rounding, exception, FPU control, or math inline behavior for this architecture. This file is a powerpc fp math component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `_FPU_CONTROL_H`, `_FPU_RC_NEAREST`, `_FPU_RC_DOWN`, `_FPU_RC_UP`, `_FPU_RC_ZERO`, `_FPU_MASK_NI`, `_FPU_MASK_ZM`, `_FPU_MASK_OM`, `_FPU_MASK_UM`, `_FPU_MASK_XM`, `_FPU_MASK_IM`, `_FPU_DEFAULT`, `_FPU_RESERVED`, `_FPU_IEEE`, `_FPU_GETCW`, `_FPU_SETCW. Direct includes: features.h. Callable symbols or assembly labels: _FPU_SETCW`.

## Control Flow
Most operations are macro or inline expansions that read or modify FPU status/control words; C helpers manipulate encoded floating-point fields and delegate to hidden libc math symbols where needed.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Included by `<fenv.h>`, `<math.h>`, libm, and code that directly controls rounding or exception state.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
