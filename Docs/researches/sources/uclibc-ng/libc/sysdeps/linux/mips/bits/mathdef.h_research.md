# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/mathdef.h

## Purpose

This header defines mips floating-point environment, math, or FPU control constants and types for uClibc.

## Important APIs and Data Structures

Macros: `_MATH_H_MATHDEF`, `FP_ILOGB0`, `FP_ILOGBNAN`, `__NO_LONG_DOUBLE_MATH.; typedefs: float_t`, `double_t`.; structs: none declared; function declarations: none declared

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
