# Research: sources/musl/src/thread/riscv32/clone.s

## Purpose
This assembly source implements the `riscv32` assembly bridge for Linux `clone` thread startup.

## Important APIs/data structures
exported/global labels: `__clone`; syscall constants referenced: `clone`, `exit`; important registers mentioned: `a0`, `a1`, `a2`, `a3`, `a4`, `a5`, `a6`, `a7`, `sp`; notable instructions/directives include `andi`, `addi`, `sw`, `mv`, `li`, `ecall`, `beqz`, `ret`, `lw`, `jalr`.

## Control flow
the wrapper rearranges the C calling convention into the Linux `clone` syscall ABI, branches separately for parent and child returns, and in the child calls the supplied start function before exiting.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros; Linux syscall ABI for `clone`, `exit`; kernel `munmap` and `exit` semantics during thread teardown.

## Integration points
linked only for the matching musl architecture subdirectory; called by generic pthread creation code after stack/TLS setup.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI; syscall numbers and negative-error return conventions are architecture-specific; child-start stack layout bugs can corrupt the new thread before C code runs.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
