# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/powerpc/setjmp.S` implements the PowerPC non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: GPRs r1, r2, r13-r31, LR, CR, optional FPR14-FPR31, optional AltiVec VRSAVE and VR20-VR31, or SPE 64-bit E500 register saves are stored after aligning the buffer.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on `ppc-asm.h`, `__ALTIVEC__`, `__SPE__`, `__powerpc64__`, `__NO_FPRS__`, `_SOFT_FLOAT`, RTEMS CPU macros, and PowerPC load/store, FPSCR, MSR, and vector instructions.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. The buffer is realigned internally to 8 or 16 bytes, and optional register groups depend on multilib and runtime MSR bits on some RTEMS builds. Header `jmp_buf` size, alignment, and feature macros must match exactly.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
