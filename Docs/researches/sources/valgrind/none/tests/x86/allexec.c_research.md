# Research: sources/valgrind/none/tests/x86/allexec.c

## Purpose
Exercises multiple exec syscall wrappers and bi-arch executable links by recursively executing `allexec32` and `allexec64` variants.

## Important APIs/Data Structures
`fork`, `wait`, `execlp`, `execve`, `environ`, and the `FORKEXECWAIT` macro are central.

## Control Flow
With argument `exec`, the program runs `test_allexec` for `./allexec32` and `./allexec64`, using several argument forms. Without that argument, it prints the argv vector it was execed with.

## Dependencies
Depends on prerequisite symlinks prepared by the harness and on fork/exec support.

## Integration Points
Integrates with Valgrind exec handling for single-arch and bi-arch x86 builds.

## Risks
The test requires external preparation of the `allexec32` and `allexec64` links. Failed execs print perror but child flow can continue to process exit behavior controlled by the macro.

## Test/Build Signals
Expected output documents each exec attempt and `child exited` markers.
