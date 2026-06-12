# Research: sources/valgrind/none/tests/async-sigs.c

## Purpose
Covers Valgrind handling of externally delivered signals across caught, uncaught, synchronous, asynchronous, blocking, and nonblocking syscall paths.

## Important APIs/Data Structures
Important local APIs/data structures include functions `handler`, `install_handler`, `do_kill`, `test`, `main`. Includes are `signal.h`, `unistd.h`, `sys/wait.h`, `stdio.h`, `stdlib.h`, `string.h`, `errno.h`, `time.h`. The code directly exercises library/syscall APIs such as `fork`, `wait`, `syscall`, `sigaction`, `signal`, `kill`, `fprintf`, `perror`. Signal handlers and `sigaction` structures are part of the observable API surface.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare. Parent/child paths are intentionally separated with `fork` and synchronized through wait/status checks. Signal-oriented paths install handlers before triggering or waiting for delivery so handler metadata and process state become part of the expected behavior.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `signal.h`, `unistd.h`, `sys/wait.h`, `stdio.h`, `stdlib.h`, `string.h`, `errno.h`, `time.h`, and Valgrind none-test `.vgtest` metadata outside this source file.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes. Signal timing and delivery can be race-sensitive, so filters and timeouts must distinguish real failures from scheduling variance.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool.
