# Research: sources/valgrind/none/tests/allexec.c

## Purpose
Tests Valgrind behavior across `exec` transitions, including bi-arch execution paths for 32-bit and 64-bit variants.

## Important APIs/Data Structures
Uses `fork`, `wait`, `execlp`, `execve`, `environ`, and two local macros: `S` for flushed stdout logging and `FORKEXECWAIT` for fork/exec/wait orchestration.

## Control Flow
When run with the single argument `exec`, the program announces and tests `./allexec32`, then `./allexec64`. Each target is executed with no extra arguments, with two constant arguments, and via `execve` using the current environment. Without that argument, the program prints the argv vector it received.

## Dependencies
Depends on POSIX process APIs and the prerequisite script that creates `allexec32` and `allexec64` links. It assumes the executable names are available in the current test directory.

## Integration Points
Used by the Nulgrind regression harness with `allexec_prepare_prereq` and expected stdout/stderr files. The same source also appears in the AMD64-specific test directory.

## Risks
The macro only prints errors and does not force a failing exit on child errors. Output ordering depends on fork/wait but is flushed to reduce nondeterminism. Solaris requires non-null `argv` for `execve`, which the test handles explicitly.

## Test/Build Signals
Expected output shows each exec-ed program's arguments followed by `child exited`. Missing links or failed exec calls produce perror output and test diffs.
