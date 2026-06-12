# Research: sources/valgrind/memcheck/tests/x86-solaris/context_eflags2.c

## Purpose
This test probes whether undefined flag state is represented correctly in a Solaris x86 signal context and after returning from a signal.

## Important APIs and Data Structures
It uses `sigaction`, `alarm`, `ucontext_t`, register indexes `EIP` and `EFL`, and inline assembly. The handler edits `uc_mcontext.gregs[EIP]` to jump out of an infinite loop.

## Control Flow
`main` creates `x1` from uninitialised heap data, installs a SIGALRM handler, arms an alarm, computes flags from `x1`, and loops until the handler rewrites the saved instruction pointer to `break_out`. It then checks overflow/sign bits in both the saved context and current flags.

## Dependencies
Dependencies include Solaris signal-context mutability, x86 register names in `<sys/regset.h>`, `alarm`, and inline x86 assembly labels.

## Integration Points
The file complements `context_eflags.c` by testing undefinedness propagation rather than only concrete flag preservation. It is built with uninitialised warnings disabled by the Solaris x86 Makefile.

## Risks
The source comment documents a known semantic weakness: eflags in the signal handler are approximate and always initialised. Timing through `alarm(2)` and instruction-pointer surgery also make it platform-sensitive.

## Test/Build Signals
The expected signal is assertion behavior and Memcheck diagnostics matching `context_eflags2.stderr.exp`. A clean build requires 32-bit x86 Solaris flags and suppressed uninitialised warnings.
