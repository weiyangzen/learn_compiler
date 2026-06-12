# Research: sources/newlib-cygwin/newlib/libc/machine/microblaze/longjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/microblaze/longjmp.S` implements the MicroBlaze non-local control transfer primitives `setjmp` and `longjmp` using the target calling convention.

## Important APIs and Data Structures

The exported APIs are the target assembly entry points for `setjmp` and `longjmp`. The central data structure is `jmp_buf`, whose slots hold the preserved registers needed to reconstruct a caller context: r1 and r13 through r31 are restored from the same four-byte slots used by `setjmp`; r6 supplies the requested resume value.

## Control Flow

`setjmp` stores the relevant callee-saved registers, stack or frame pointer, and return state into the caller-provided buffer, then returns zero. `longjmp` reloads the saved state, substitutes return value one when the requested value is zero, and branches back through the saved return address or restored link register.

## Dependencies

The file depends on MicroBlaze `lwi`, `rtsd`, and ABI register assignments for arguments and return values.

## Integration Points

These routines back the standard C `<setjmp.h>` interface for this architecture. Their buffer layout must match newlib headers, compiler ABI expectations, debugger unwind assumptions, and any multilib variants selected by the build.

## Risks

The main risk is buffer-layout drift: one incorrect offset, omitted saved register, or ISA-mode mismatch corrupts resumed execution. This implementation returns the raw `val` from r6 and does not visibly coerce zero to one, so callers depend on the exact newlib/ABI contract around `longjmp(env, 0)`.

## Test and Build Signals

Build signals are successful assembly for the target multilib and absence of duplicate `setjmp`/`longjmp` definitions. Runtime signals are C tests where `setjmp` first returns zero, `longjmp(env, n)` resumes with `n`, and `longjmp(env, 0)` resumes with one while preserved registers survive.
