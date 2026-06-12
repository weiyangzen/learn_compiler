# Research: sources/musl/src/thread/s390x/__tls_get_offset.s

## Purpose
This assembly source provides `s390x` TLS/thread-pointer helper code used by musl thread-local access.

## Important APIs/data structures
exported/global labels: `__tls_get_offset`; important registers mentioned: `r3`, `a0`, `a1`, `r1`, `r2`, `r12`, `r0`, `r4`, `r5`, `r14`; notable instructions/directives include `ear`, `sllg`, `la`, `lg`, `ag`, `sgr`, `br`.

## Control flow
the code writes or reads the architecture thread pointer/TLS register and returns directly to the caller.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros.

## Integration points
linked only for the matching musl architecture subdirectory; used by TLS initialization and `pthread_self`-style thread pointer access.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
