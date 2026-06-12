# Research: sources/valgrind/none/tests/coolo_sigaction.cpp

## Purpose
C++ regression test for installing and restoring a SIGCHLD action while preserving expected handler behavior.

## Important APIs/Data Structures
Important local APIs/data structures include functions `theHandler`, `setupHandlers`, `main`. Includes are `signal.h`, `stdio.h`, `stdlib.h`, `unistd.h`. The code directly exercises library/syscall APIs such as `write`, `sigaction`, `signal`, `sigprocmask`, `printf`. Signal handlers and `sigaction` structures are part of the observable API surface.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare. Signal-oriented paths install handlers before triggering or waiting for delivery so handler metadata and process state become part of the expected behavior.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `signal.h`, `stdio.h`, `stdlib.h`, `unistd.h`, and Valgrind none-test `.vgtest` metadata outside this source file.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes. Signal timing and delivery can be race-sensitive, so filters and timeouts must distinguish real failures from scheduling variance. Descriptor-oriented tests can leak by design; failures should be interpreted through the fd-leak expected-output path, not as ordinary cleanup bugs.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool.
