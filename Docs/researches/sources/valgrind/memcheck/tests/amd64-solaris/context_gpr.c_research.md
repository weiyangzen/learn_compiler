# Research: sources/valgrind/memcheck/tests/amd64-solaris/context_gpr.c

## Purpose
Tests propagation of amd64 general-purpose register values and undefined origins through a Solaris signal handler.

## Important APIs/Data Structures
Uses `siginfo_t`, `ucontext_t`, `REG_RAX`/`REG_RBX`/`REG_RCX`/`REG_RDX`/`REG_RSI`/`REG_RDI`/`REG_RIP`, global undefined `x0`, and a `break_out` label reached by editing the saved RIP.

## Control Flow
Main installs a SIGALRM handler, seeds registers in inline assembly, and spins until the alarm arrives. The handler copies context, writes undefined `x0` to saved RCX, and changes saved RIP to `break_out`. After return, main prints context and post-handler registers and checks undefined RBX/RCX values.

## Dependencies
Depends on Solaris signal context layout, alarm delivery, amd64 inline assembly constraints, and Memcheck origin propagation.

## Integration Points
Built by `amd64-solaris/Makefile.am` with warning suppression and paired with stdout/stderr expected files.

## Risks
Signal timing, register constraints, and direct saved-RIP mutation are fragile. Compiler changes could alter register allocation around the inline assembly.

## Test/Build Signals
Passing signal is successful break out of the loop, expected printed register values, and correct Memcheck undefined-origin reports.
