# Research: sources/musl/src/thread/microblaze/__unmapself.s

## Purpose
This assembly source performs the architecture-specific thread-exit unmap-and-exit sequence on `microblaze`.

## Important APIs/data structures
exported/global labels: `__unmapself`; important registers mentioned: `r12`, `r0`, `r14`; notable instructions/directives include `ori`, `brki`, `nop`.

## Control flow
the code issues `munmap` on the exiting thread stack mapping and then performs an exit syscall without returning to unmapped memory.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros.

## Integration points
linked only for the matching musl architecture subdirectory; called during pthread exit to release the thread stack mapping.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
