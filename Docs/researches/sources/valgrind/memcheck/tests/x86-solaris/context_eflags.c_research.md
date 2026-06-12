# Research: sources/valgrind/memcheck/tests/x86-solaris/context_eflags.c

## Purpose
This test validates that x86 Solaris signal delivery and return preserve the overflow and sign bits in `eflags` as seen by Memcheck and the guest program.

## Important APIs and Data Structures
It uses `sigaction` with `SA_SIGINFO`, `siginfo_t`, `ucontext_t`, Solaris register indexes from `<sys/regset.h>`, and inline x86 assembly. The macros `OBIT` and `SBIT` extract overflow and sign flags from an `eflags` value.

## Control Flow
`main` installs a SIGUSR1 handler, sets overflow/sign flags in assembly, invokes the Solaris syscall trap for `SYS_kill`, saves flags after handler return, then prints flag values captured in the handler and after return.

## Dependencies
The test depends on Solaris x86 syscall trap convention `int $0x91`, `SYS_kill`, signal contexts exposing `uc_mcontext.gregs[EFL]`, and 32-bit x86 assembly.

## Integration Points
It is part of the x86 Solaris Memcheck context tests registered by `Makefile.am`. Expected stdout compares handler and post-return flag state.

## Risks
Signal context layout, syscall trap ABI, or compiler register allocation changes can break the inline assembly. The test is Solaris/x86 specific.

## Test/Build Signals
A passing run prints overflow/sign values for both signal-handler context and post-handler execution, matching the expected stdout file.
