# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sysdep.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sysdep.h` defines assembler and syscall helper macros used by this architecture's low-level libc assembly. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `name`, `C_SYMBOL_NAME(name);`, `__x86.get_pc_thunk.reg;. Important macros include _LINUX_I386_SYSDEP_H`, `ALIGNARG(log2)`, `ASM_TYPE_DIRECTIVE(name,typearg)`, `ASM_SIZE_DIRECTIVE(name)`, `NO_UNDERSCORES`, `ENTRY(name)`, `END(name)`, `syscall_error`, `mcount`, `JUMPTARGET(name)`, `SYSCALL_PIC_SETUP`, `SETUP_PIC_REG(reg)`, `LOAD_PIC_REG(reg)`, `L(name)`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <sys/syscall.h>`, `#include <common/sysdep.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is an internal architecture support header used by neighboring assembly/C files and generic libc code that needs exact register, stack, or floating-point ABI details.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
