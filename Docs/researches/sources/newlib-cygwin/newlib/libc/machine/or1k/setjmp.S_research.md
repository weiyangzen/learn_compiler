# Research: sources/newlib-cygwin/newlib/libc/machine/or1k/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/or1k/setjmp.S` implements the OpenRISC 1000 non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: r1, r2, r9 return address, preserved even registers r14-r30, and the status register are saved; r10/TLS and caller-saved registers are skipped.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on OR1K SPR access, optional delay-slot macros `__OR1K_NODELAY__` and `__OR1K_DELAY__`, and r3/r4 argument conventions.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. Restoring the status register changes processor state as part of `longjmp`, so saved contexts must not cross incompatible privilege or interrupt-state boundaries.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
