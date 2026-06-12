# Research: sources/musl/src/thread/or1k/clone.s

## Purpose
This assembly source implements the `or1k` assembly bridge for Linux `clone` thread startup.

## Important APIs/data structures
exported/global labels: `__clone`; syscall constants referenced: `clone`, `exit`; important registers mentioned: `r3`, `r4`, `r5`, `r6`, `sp`, `r11`, `r0`, `r1`, `r7`, `r9`, `r2`; notable instructions/directives include `l.xori`, `l.and`, `l.addi`, `l.sw`, `l.ori`, `l.lwz`, `l.sys`, `l.sfeqi`, `l.bf`, `l.nop`, `l.jr`, `l.jalr`.

## Control flow
the wrapper rearranges the C calling convention into the Linux `clone` syscall ABI, branches separately for parent and child returns, and in the child calls the supplied start function before exiting.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros; Linux syscall ABI for `clone`, `exit`.

## Integration points
linked only for the matching musl architecture subdirectory; called by generic pthread creation code after stack/TLS setup.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI; syscall numbers and negative-error return conventions are architecture-specific; child-start stack layout bugs can corrupt the new thread before C code runs.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
