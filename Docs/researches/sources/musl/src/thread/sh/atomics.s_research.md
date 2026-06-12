# Research: sources/musl/src/thread/sh/atomics.s

## Purpose
This assembly source provides `sh` out-of-line atomic primitives for musl synchronization code.

## Important APIs/data structures
exported/global labels: `__sh_cas_gusa`, `__sh_cas_llsc`, `__sh_cas_imask`, `__sh_cas_cas_l`; important registers mentioned: `r2`, `r3`, `r0`, `r1`, `r4`, `r15`, `r5`; notable instructions/directives include `mov.l`, `mov`, `mova`, `cmp`, `bf`, `rts`, `stc`, `or`, `ldc`.

## Control flow
each exported helper performs the architecture atomic sequence, retries on failed exclusive/CAS operations, and returns the requested old or new value.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros.

## Integration points
linked only for the matching musl architecture subdirectory; used by shared thread synchronization primitives when inline atomics are unavailable or centralized.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
