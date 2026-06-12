# Research: sources/newlib-cygwin/newlib/libc/machine/nds32/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/nds32/setjmp.S` implements the NDS32 non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: callee-saved GPRs r6-r14, compatibility slots r16-r19, or reduced-register layout with r31 are saved; optional FPU builds also save fpcfg.freg and selected fd registers.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on NDS32 reduced-register and FPU macros such as `__NDS32_REDUCED_REGS__`, `__NDS32_EXT_FPU_SP__`, and `__NDS32_EXT_FPU_DP__`.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. The FPU save set changes with runtime `fpcfg.freg`, and the code aligns the buffer before doubleword saves. Header sizing and GDB layout assumptions must remain synchronized.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
