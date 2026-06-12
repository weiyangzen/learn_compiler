# Research: sources/newlib-cygwin/newlib/libc/machine/msp430/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/msp430/setjmp.S` implements the MSP430 non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: the return PC, SP, and r4-r10 are saved, with different slot widths for small and `__MSP430X_LARGE__` modes.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on MSP430 small versus large code model instructions (`mov.w`/`ret` versus `mova`/`reta`) and r12/r13 argument conventions.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. Small and large code models have different offsets; mixing object files or headers from the wrong model breaks all non-local jumps.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
