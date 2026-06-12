# Research: sources/valgrind/none/tests/fdleak_socketpair.c

## Purpose
Fd-leak test that creates an AF_UNIX socket pair and exits with the descriptors open.

## Important APIs/Data Structures
Important local APIs/data structures include functions `main`. Includes are `sys/types.h`, `sys/socket.h`, `unistd.h`, `fdleak.h`, `sys/errno.h`. The code directly exercises library/syscall APIs such as `socket`, `socketpair`. It uses the shared `DO(op)` helper from `fdleak.h` for checked descriptor operations.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare. Socket tests create endpoint resources and often leave descriptors open to be reported by Valgrind fd-leak checking.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `sys/types.h`, `sys/socket.h`, `unistd.h`, `fdleak.h`, `sys/errno.h`, and Valgrind none-test `.vgtest` metadata outside this source file.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail. For fd-leak tests, shared filters normalize descriptors while the program creates the leak pattern.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes. Descriptor-oriented tests can leak by design; failures should be interpreted through the fd-leak expected-output path, not as ordinary cleanup bugs.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool.
