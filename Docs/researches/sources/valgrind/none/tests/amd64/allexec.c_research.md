# Research: sources/valgrind/none/tests/amd64/allexec.c

## Purpose
Provides the amd64 architecture-local copy of the `allexec` exec-family regression test. It verifies that exec transitions work for amd64 and paired bi-arch links.

## Important APIs/Data Structures
Uses the same structures as the shared test: POSIX `fork`, `wait`, `execlp`, `execve`, `environ`, macro `S` for flushed output, macro `FORKEXECWAIT`, and function `test_allexec`.

## Control Flow
With argument `exec`, `main` tests `./allexec32` and `./allexec64`, each through three exec variants. Otherwise it prints the program name and arguments it was execed with.

## Dependencies
Depends on prepared `allexec32` and `allexec64` links, POSIX process APIs, and amd64 build selection in the makefile.

## Integration Points
Built by `amd64/Makefile.am` and coordinated with `none/tests/allexec_prepare_prereq` and `.vgtest` files. It mirrors the top-level `none/tests/allexec.c` behavior for architecture-specific builds.

## Risks
The parent process logs child exit but does not inspect success status in detail. The code assumes a clean test directory with prepared link names.

## Test/Build Signals
Passing output shows each target execution, the printed argv variants, and `child exited` lines. Exec or fork problems print perror diagnostics.
