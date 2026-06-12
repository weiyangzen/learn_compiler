# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/setjmp.S` implements the MN10300 non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: d2, d3, mdr, a2, a3, sp, and optionally AM33 r4-r7 and AM33_2 fs4-fs19 are saved.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on MN10300/AM33 assembler modes, `__AM33__`, `__AM33_2__`, leading-underscore symbols, and ABI return instructions `rets`/`retf`.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. Optional AM33 and AM33_2 register saves mean `jmp_buf` size and layout must match the multilib exactly.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
