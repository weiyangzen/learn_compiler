# Research: sources/valgrind/none/tests/floored.c

## Purpose
Math-library smoke test that converts `floor(2.90)` to an integer and prints a deterministic result.

## Important APIs/Data Structures
Important local APIs/data structures include functions `main`, `xToI`. Includes are `math.h`, `stdio.h`. The code directly exercises library/syscall APIs such as `printf`.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `math.h`, `stdio.h`, and Valgrind none-test `.vgtest` metadata outside this source file.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool.
