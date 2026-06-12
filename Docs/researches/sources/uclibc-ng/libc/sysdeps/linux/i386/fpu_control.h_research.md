# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/fpu_control.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/fpu_control.h` defines x87 control-word masks, defaults, and helper macros for the i386 floating-point environment. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_FPU_CONTROL_H`, `_FPU_MASK_IM`, `_FPU_MASK_DM`, `_FPU_MASK_ZM`, `_FPU_MASK_OM`, `_FPU_MASK_UM`, `_FPU_MASK_PM`, `_FPU_EXTENDED`, `_FPU_DOUBLE`, `_FPU_SINGLE`, `_FPU_RC_NEAREST`, `_FPU_RC_DOWN`, `_FPU_RC_UP`, `_FPU_RC_ZERO. Typedefs include typedef unsigned int fpu_control_t __attribute__ ((__mode__ (__HI__))). Extern declarations include extern fpu_control_t __fpu_control`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <features.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is an internal architecture support header used by neighboring assembly/C files and generic libc code that needs exact register, stack, or floating-point ABI details.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
