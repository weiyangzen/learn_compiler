# Research: sources/valgrind/none/tests/faultstatus.c

## Purpose
Fault-signal metadata regression that validates `siginfo_t` fields for traps such as divide-by-zero, bad memory access, and bus errors.

## Important APIs/Data Structures
Important local APIs/data structures include functions `testsig`, `testcode`, `testaddr`, `handler`, `test1`, `test2`, `test3`, `test4`, `main`, `zero`. Includes are `signal.h`, `stdio.h`, `stdlib.h`, `fcntl.h`, `setjmp.h`, `tests/sys_mman.h`, `unistd.h`, `../../config.h`. Macros include `DIVISION_BY_ZERO_TRIGGERS_FPE`, `DIVISION_BY_ZERO_SI_CODE`, `DIVISION_BY_ZERO_SI_CODE`, `DIVISION_BY_ZERO_TRIGGERS_FPE`, `DIVISION_BY_ZERO_SI_CODE`, `DIVISION_BY_ZERO_TRIGGERS_FPE`, `DIVISION_BY_ZERO_SI_CODE`, `BUS_ERROR_SI_CODE`, `BUS_ERROR_SI_CODE`, `BADADDR`, `FILESIZE`, `MAPSIZE`, and 1 more. The code directly exercises library/syscall APIs such as `open`, `close`, `fcntl`, `mmap`, `sigaction`, `signal`, `raise`, `unlink`, `fprintf`, `perror`. Signal handlers and `sigaction` structures are part of the observable API surface.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare. Signal-oriented paths install handlers before triggering or waiting for delivery so handler metadata and process state become part of the expected behavior.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `signal.h`, `stdio.h`, `stdlib.h`, `fcntl.h`, `setjmp.h`, `tests/sys_mman.h`, `unistd.h`, `../../config.h`, and Valgrind none-test `.vgtest` metadata outside this source file.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes. Signal timing and delivery can be race-sensitive, so filters and timeouts must distinguish real failures from scheduling variance. Descriptor-oriented tests can leak by design; failures should be interpreted through the fd-leak expected-output path, not as ordinary cleanup bugs.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool.
