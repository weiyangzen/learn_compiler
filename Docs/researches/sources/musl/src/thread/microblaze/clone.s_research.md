# Research: sources/musl/src/thread/microblaze/clone.s

## Purpose
This assembly source implements the `microblaze` assembly bridge for Linux `clone` thread startup.

## Important APIs/data structures
exported/global labels: `__clone`; important registers mentioned: `r5`, `r6`, `r7`, `r8`, `r9`, `r10`, `r1`, `r12`, `r0`, `r14`, `r3`, `r15`; notable instructions/directives include `andi`, `addi`, `swi`, `ori`, `lwi`, `brki`, `beqi`, `rtsd`, `nop`, `brald`.

## Control flow
the wrapper rearranges the C calling convention into the Linux `clone` syscall ABI, branches separately for parent and child returns, and in the child calls the supplied start function before exiting.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros.

## Integration points
linked only for the matching musl architecture subdirectory; called by generic pthread creation code after stack/TLS setup.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI; child-start stack layout bugs can corrupt the new thread before C code runs.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
