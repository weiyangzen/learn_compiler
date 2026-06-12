# Research: sources/musl/src/thread/i386/tls.s

## Purpose
This assembly source provides `i386` TLS/thread-pointer helper code used by musl thread-local access.

## Important APIs/data structures
exported/global labels: `___tls_get_addr`; important registers mentioned: `gs`, `edx`, `eax`, `ecx`; notable instructions/directives include `mov`, `add`, `ret`.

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
