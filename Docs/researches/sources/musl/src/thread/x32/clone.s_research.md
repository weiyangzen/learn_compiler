# Research: sources/musl/src/thread/x32/clone.s

## Purpose
This assembly source implements the `x32` assembly bridge for Linux `clone` thread startup.

## Important APIs/data structures
exported/global labels: `__clone`; syscall constants referenced: `clone`, `exit`; important registers mentioned: `eax`, `rdi`, `r11`, `rdx`, `r8`, `r9`, `rsp`, `r10`, `rsi`, `ebp`, `edi`; notable instructions/directives include `movl`, `mov`, `and`, `sub`, `syscall`, `test`, `jnz`, `xor`, `pop`, `call`, `hlt`.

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
