# Research: sources/valgrind/none/tests/x86/int.c

## Purpose

`int.c` is a minimal x86 test that executes a software interrupt instruction, `int $129`, then exits. Its purpose is to exercise Valgrind's handling of an explicit IA-32 interrupt instruction in a small standalone program.

## Important APIs/Data Structures

The file defines only `main(int argc, char **argv)`. It uses inline assembly via `asm("int $129")` and the C library `exit(0)`. There are no custom data structures.

## Control Flow

`main` executes the interrupt instruction unconditionally and then calls `exit(0)`. If the interrupt is not handled or is delivered unexpectedly by the host environment, control may not reach the `exit` call.

## Dependencies

The source depends on `<stdlib.h>`, GCC-style inline assembly, an x86 assembler, and a runtime environment where interrupt vector 129 behavior is meaningful for the test harness. The file itself does not include Valgrind-specific headers.

## Integration Points

It integrates with the Valgrind x86 `none` test suite as a decoder/runtime edge case. It can expose whether Valgrind treats `int` instructions as unsupported, signal-generating, syscall-like, or pass-through guest events.

## Risks

The main risk is host and OS sensitivity: a software interrupt may be privileged, unhandled, or interpreted differently depending on platform and execution mode. The lack of output means the test relies on exit status or harness expectations rather than textual comparison.

## Test/Build Signals

Build success requires compiling as x86 with GCC-style assembly. Runtime signals are whether the program reaches normal exit or whether Valgrind reports a controlled unsupported-instruction, signal, or interrupt-handling outcome expected by the suite.
