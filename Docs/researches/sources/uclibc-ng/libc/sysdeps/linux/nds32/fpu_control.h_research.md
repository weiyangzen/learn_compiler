# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/fpu_control.h

## Purpose
Defines NDS32 Linux floating-point control word types and get/set macros for libc floating-point environment support.

## Important APIs/Data Structures
The important surface includes macros/constants `_FPU_MASK_IEX`, `_FPU_MASK_UDF`, `_FPU_MASK_OVF`, `_FPU_MASK_DBZ`, `_FPU_MASK_IVO`, `_FPU_RESERVED`, `_FPU_DEFAULT`, `_FPU_IEEE`, `_FPU_GETCW(cw)`, `_FPU_SETCW(cw); typedefs fpu_control_t`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is self-contained apart from compiler and kernel definitions already in scope.

## Dependencies
the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated by inclusion from nearby architecture sources or by the architecture object list in the build system.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
