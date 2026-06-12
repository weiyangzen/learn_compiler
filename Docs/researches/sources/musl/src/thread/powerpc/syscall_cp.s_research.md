# Research: sources/musl/src/thread/powerpc/syscall_cp.s

## Purpose
This assembly source implements the `powerpc` cancellable-syscall assembly window used by musl cancellation points.

## Important APIs/data structures
exported/global labels: `__cp_begin`, `__cp_end`, `__cp_cancel`, `__syscall_cp_asm`; important registers mentioned: `r0`, `r1`, `r2`, `r3`, `r4`, `r5`, `r10`, `r11`, `r12`, `r13`, `r14`, `r6`, `r7`, `r8`, `r9`; notable instructions/directives include `lwz`, `cmpwi`, `beq`, `b`, `mr`, `sc`, `bnslr`, `neg`, `blr`.

## Control flow
the code marks a cancellation window, checks the thread cancel flag, performs the syscall with architecture calling conventions, and routes cancelled execution to `__cancel`.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros; musl cancellation-point protocol and `__cancel` handler.

## Integration points
linked only for the matching musl architecture subdirectory; called by libc wrappers that are POSIX cancellation points.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI; cancellation windows must remain discoverable by unwinding/signal code and cannot move across the syscall instruction casually.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
