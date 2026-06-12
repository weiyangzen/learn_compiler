# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/__longjmp.c

## Purpose

This file restores a MIPS `jmp_buf` and resumes execution for `longjmp`, with ABI-specific handling for general registers, stack/frame pointers, program counter, global pointer, and optional floating-point state.

## Important APIs and Data Structures

The main API is hidden `void __longjmp(__jmp_buf env`, `int val) attribute_noreturn. It uses env[0].__fpregs`, `__fpc_csr`, `__gp`, `__regs`, `__pc`, `__sp`, `and __fp`, with conditional code for O32, N32, and N64 MIPS ABIs.

## Control Flow

Control flow restores floating-point callee-saved registers and FCSR when hard float is enabled, restores `$gp`, callee-saved integer registers, saved PC, stack pointer, and frame pointer, places either the requested value or one into return register `$2`, and jumps to the saved PC register.

## Dependencies

It depends on `<setjmp.h>`, `<sgidefs.h>`, uClibc feature macros for float/soft-float, and GCC inline assembly with fixed MIPS register names.

## Integration Points

It integrates with `setjmp.S`, `setjmp_aux.c`, `bits/setjmp.h`, `and all public MIPS longjmp` entry points. The ABI conditionals keep one source usable across O32/N32/N64.

## Risks

The function is highly layout-sensitive. Wrong ABI tests, missing FPU restore, or restoring `sp`/`fp` too early can corrupt execution. It also relies on GCC honoring fixed-register inline assembly.

## Test/Build Signals

Build signals include compiling with GCC for each supported MIPS ABI and float mode. Runtime signals are setjmp/longjmp tests covering zero and nonzero values, preserved callee registers, FPU register preservation, and O32/N32/N64 variants.
