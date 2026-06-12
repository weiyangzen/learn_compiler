# Research: sources/valgrind/none/tests/mips32/allexec.c

## Purpose
This file tests exec-family behavior by forking child processes and executing architecture-specific symlinked test binaries. It also acts as the program that prints its arguments after being exec-ed.

## Important APIs/Data Structures
- `S(...)` writes and flushes stdout immediately.
- `FORKEXECWAIT(exec_call)` forks, executes in the child, waits in the parent, and prints `child exited`.
- `test_allexec` runs `execlp` with no extra arguments, `execlp` with two constant arguments, and `execve` with an explicit `argv` and inherited `environ`.

## Control Flow
When invoked with a single `exec` argument, `main` announces and tests `./allexec32` and `./allexec64`. Otherwise, it prints `program exec-ed:` followed by its received argument vector. Parent processes wait for each child before continuing.

## Dependencies
The file depends on POSIX process APIs from `<unistd.h>` and `<sys/wait.h>`, `extern char **environ`, and prepared `allexec32`/`allexec64` links. It also includes standard C headers for string matching and diagnostics.

## Integration Points
`Makefile.am` builds `allexec` with `@FLAG_W_NO_NONNULL@`. The comments note external preparation by `allexec_prepare_prereq`, which creates same-arch or bi-arch links used by the test harness.

## Risks
The test depends on filesystem setup outside this file; missing `allexec32` or `allexec64` links produce exec failures. Fork/exec output ordering is controlled by flushing but still depends on child process creation succeeding. Solaris portability is handled by avoiding a NULL `argv` for `execve`.

## Test/Build Signals
Passing output includes the parent announcements, child `program exec-ed:` lines for each exec form, and `child exited` after each wait. Failures appear as `exec failed`, `cannot fork`, or wait diagnostics in stdout/stderr.
