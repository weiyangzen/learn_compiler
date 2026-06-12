# Research: sources/valgrind/memcheck/tests/x86-solaris/context_gpr.c

## Purpose
This test checks preservation and definedness propagation of x86 general-purpose registers across Solaris signal handling.

## Important APIs and Data Structures
It uses `ucontext_t`, `siginfo_t`, register indexes `EAX`, `EBX`, `ECX`, `EDX`, `ESI`, and `EDI`, and inline x86 assembly. Static `x0` holds an undefined zero that the signal handler writes into saved `ECX`.

## Control Flow
`main` creates two undefined-zero values, installs a SIGUSR1 handler, loads GPRs with a mixture of undefined and defined values, triggers a `SYS_kill` trap, then captures registers after return. The handler copies the incoming context and mutates the saved `ECX` value before returning.

## Dependencies
The file depends on Solaris x86 signal context register arrays, raw syscall trap `int $0x91`, and stable register constraints in GCC inline assembly.

## Integration Points
It feeds expected stdout/stderr for the x86 Solaris context test group. It exercises Memcheck's ability to preserve undefinedness through both saved contexts and handler-edited contexts.

## Risks
Register allocation constraints and ABI details are delicate. The test assumes undefined heap values are numerically zero while still tracked as undefined by Memcheck.

## Test/Build Signals
Success prints defined register values for handler and post-return states, with expected Memcheck undefined-value diagnostics for `EBX` and handler-provided `ECX`.
