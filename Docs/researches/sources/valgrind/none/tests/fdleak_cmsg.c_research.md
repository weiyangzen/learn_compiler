# Research: sources/valgrind/none/tests/fdleak_cmsg.c

## Purpose
File-descriptor leak test for descriptor passing over Unix-domain sockets with ancillary `SCM_RIGHTS` control messages.

## Important APIs/Data Structures
Important local APIs/data structures include functions `server`, `client`, `main`. Includes are `sys/socket.h`, `string.h`, `sys/types.h`, `sys/wait.h`, `sys/un.h`, `stdio.h`, `fcntl.h`, `unistd.h`, `stdlib.h`, `errno.h`, `fdleak.h`, `sys/uio.h`. The code directly exercises library/syscall APIs such as `open`, `write`, `fork`, `wait`, `socket`, `bind`, `listen`, `accept`, `connect`, `fcntl`, `unlink`, `perror`. It uses the shared `DO(op)` helper from `fdleak.h` for checked descriptor operations.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare. Parent/child paths are intentionally separated with `fork` and synchronized through wait/status checks. Socket tests create endpoint resources and often leave descriptors open to be reported by Valgrind fd-leak checking.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `sys/socket.h`, `string.h`, `sys/types.h`, `sys/wait.h`, `sys/un.h`, `stdio.h`, `fcntl.h`, `unistd.h`, `stdlib.h`, `errno.h`, `fdleak.h`, `sys/uio.h`, and Valgrind none-test `.vgtest` metadata outside this source file.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail. For fd-leak tests, shared filters normalize descriptors while the program creates the leak pattern.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes. Descriptor-oriented tests can leak by design; failures should be interpreted through the fd-leak expected-output path, not as ordinary cleanup bugs.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool.
