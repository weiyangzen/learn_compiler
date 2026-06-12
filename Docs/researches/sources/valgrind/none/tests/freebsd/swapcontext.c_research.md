# Research: sources/valgrind/none/tests/freebsd/swapcontext.c

## Purpose
FreeBSD ucontext regression that swaps into a manually allocated stack and returns to main context.

## Important APIs/Data Structures
Important local APIs/data structures include functions `func`, `main`. Includes are `stdlib.h`, `stdio.h`, `ucontext.h`, `errno.h`. Macros include `STACK_SIZE`. The code directly exercises library/syscall APIs such as `malloc`, `free`, `printf`, `perror`.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `stdlib.h`, `stdio.h`, `ucontext.h`, `errno.h`, and Valgrind none-test `.vgtest` metadata outside this source file. The source is FreeBSD-specific and depends on FreeBSD procfs, sysctl, umtx, or interpreter paths as applicable.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool.
