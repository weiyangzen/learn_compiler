# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/fpu_control.h

## Purpose

This header defines mips floating-point environment, math, or FPU control constants and types for uClibc.

## Important APIs and Data Structures

Macros: `_FPU_CONTROL_H`, `_FPU_RESERVED`, `_FPU_DEFAULT`, `_FPU_GETCW`, `_FPU_SETCW`, `_FPU_MASK_V`, `_FPU_MASK_Z`, `_FPU_MASK_O`, `_FPU_MASK_U`, `_FPU_MASK_I`, `_FPU_FLUSH_TZ`, `_FPU_ABS2008`, `_FPU_NAN2008`, `_FPU_RC_NEAREST`, `_FPU_RC_ZERO`, `_FPU_RC_UP`, `_FPU_RC_DOWN`, `_FPU_RC_MASK; additional symbols are present in the file.; typedefs: fpu_control_t`.; structs: none declared; function declarations: none declared

## Control Flow

There is no direct runtime flow; macros and typedefs describe exception bits, rounding modes, control words, or math type properties consumed by libm and public headers.

## Dependencies

It depends on architecture FPU register layout, compiler floating-point mode, and uClibc math feature configuration.

## Integration Points

It integrates `<fenv.h>`, math functions, and low-level FPU control code with the target ABI.

## Risks

Incorrect exception or rounding constants break standards conformance and can make libm save/restore the wrong FPU state.

## Test/Build Signals

Build signals are math/fenv header compile tests. Runtime signals are fenv exception, rounding-mode, and libm conformance tests on hard-float and soft-float variants.
