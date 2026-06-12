# Research: sources/newlib-cygwin/newlib/libc/machine/necv70/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/necv70/setjmp.S` implements the NEC V70 non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: paired registers r15/r17/r19/r21/r23, saved caller words, fp, ap, sp, and the return target are stored through the buffer pointer.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on NEC V70 instructions, leading-underscore symbols, `ap`-relative argument access, and `ret`/`jmp` ABI behavior.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. The code jumps through the saved return address rather than returning normally; offset order must match the target `jmp_buf` definition.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
