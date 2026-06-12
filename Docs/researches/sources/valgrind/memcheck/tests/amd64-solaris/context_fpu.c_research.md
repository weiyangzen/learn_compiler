# Research: sources/valgrind/memcheck/tests/amd64-solaris/context_fpu.c

## Purpose
Tests x87 floating-point stack value and definedness propagation into and out of a Solaris signal handler.

## Important APIs/Data Structures
Uses `siginfo_t`, `ucontext_t`, a `SA_SIGINFO` handler, uninitialized heap-derived vector/scalar values, inline assembly, and x87 `st[0..7]` values in `uc_mcontext.fpregs.fp_reg_set.fpchip_state`.

## Control Flow
Main installs a signal handler, seeds architectural registers with a mix of defined constants and undefined heap-derived values, triggers SIGUSR1 via the `kill` syscall, then stores post-handler register state. The handler copies the incoming context and may alter saved register state before return. Main prints defined values and uses conditionals on undefined values to force Memcheck checks.

## Dependencies
Depends on Solaris `ucontext.h`, `sys/syscall.h`, amd64 FP/SSE register layout, and Memcheck origin/definedness tracking across signal frames.

## Integration Points
Built from the amd64 Solaris Makefile with uninitialized-warning suppression and compared with stdout/stderr expectations.

## Risks
The tests are tightly coupled to Solaris context structure names and register save formats. The intentional undefined reads must remain visible to Memcheck without being optimized away.

## Test/Build Signals
Passing signal is expected printed register values and Memcheck diagnostics/origins for the deliberately undefined slots.
