# Research: sources/musl/src/thread/or1k/__unmapself.s

## Purpose
This assembly source performs the architecture-specific thread-exit unmap-and-exit sequence on `or1k`.

## Important APIs/data structures
exported/global labels: `__unmapself`; syscall constants referenced: `munmap`, `exit`; important registers mentioned: `r11`, `r0`, `r3`; notable instructions/directives include `l.ori`, `l.sys`.

## Control flow
the code issues `munmap` on the exiting thread stack mapping and then performs an exit syscall without returning to unmapped memory.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros; Linux syscall ABI for `munmap`, `exit`.

## Integration points
linked only for the matching musl architecture subdirectory; called during pthread exit to release the thread stack mapping.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI; syscall numbers and negative-error return conventions are architecture-specific.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
