# Research: sources/valgrind/memcheck/tests/amd64-solaris/context_rflags.c

## Purpose
Tests propagation of defined overflow and sign flags through Solaris signal delivery on amd64.

## Important APIs/Data Structures
Defines `OBIT` and `SBIT` helpers for RFLAGS bits. Uses `siginfo_t`, `ucontext_t`, `REG_RFL`, `pushfq`, `popq`, and the `kill` syscall.

## Control Flow
Main installs a SIGUSR1 handler, sets OF and SF via an add instruction, triggers the handler through syscall, captures post-return RFLAGS, and prints OF/SF values from both the saved context and after return.

## Dependencies
Depends on Solaris `ucontext_t` general-register layout and amd64 flags semantics.

## Integration Points
Built by the amd64 Solaris Makefile and compared with `context_rflags.stdout.exp`.

## Risks
Only OF and SF are tested, so broader RFLAGS propagation can regress unnoticed. Delivery after a syscall has special flag-saving behavior noted in the related `context_rflags2` test.

## Test/Build Signals
Passing signal is matching printed overflow/sign values before and after handler return.
