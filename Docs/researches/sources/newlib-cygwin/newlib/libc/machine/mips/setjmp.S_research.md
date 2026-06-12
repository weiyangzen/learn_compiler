# Research: sources/newlib-cygwin/newlib/libc/machine/mips/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mips/setjmp.S` implements the MIPS non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: GPR slots save `$16`-`$23`, `$29`, `$30`, and `$31`; hard-float builds also save ABI-specific callee-saved FPRs, with special o32 FPXX/FP64 alignment handling.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on `_MIPS_SIM`, `__mips64`, `__mips_hard_float`, `__mips_fpr`, `__mips16`, and MIPS load/store instructions selected by word size and FPR width.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. The o32 FPR realignment logic deliberately moves `$31` in one alignment case to preserve old `jmp_buf` alignment compatibility; changes here can break existing objects.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
