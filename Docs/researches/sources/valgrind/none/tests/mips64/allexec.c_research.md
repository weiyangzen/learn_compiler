# Research: sources/valgrind/none/tests/mips64/allexec.c

## Purpose
This file tests Valgrind handling of `exec*` system calls in MIPS64 and bi-arch test setups. It either prints its arguments after being execed, or, when invoked with the single argument `exec`, forks children that exec `./allexec32` and `./allexec64` through several exec APIs.

## Important APIs/Data Structures
- `extern char **environ` supplies the inherited environment to `execve`.
- `S(...)` wraps `fprintf(stdout, ...)` plus `fflush(stdout)` so parent/child output is ordered enough for the test harness.
- `FORKEXECWAIT(exec_call)` forks, runs the supplied exec expression in the child, reports exec/fork/wait errors with `perror`, and prints `child exited` after a successful wait.
- `test_allexec(char *exec)` invokes `execlp` with no extra arguments, `execlp` with two constant arguments, and `execve` with an explicit one-element argv vector.

## Control Flow
`main` checks for exactly one argument equal to `exec`. In that driver mode it prints that it will exec `./allexec32`, runs `test_allexec` for that path, then repeats for `./allexec64`. Without that argument, it prints `program exec-ed:` followed by all argv entries and exits. Each child that successfully execs re-enters the non-driver path and emits its argv list.

## Dependencies
The source depends on POSIX process APIs from `<unistd.h>`, `<sys/types.h>`, and `<sys/wait.h>`, string comparison from `<string.h>`, and stdio. The comments note that prerequisite setup creates `allexec32` and `allexec64` links, even on single-arch builds, so the test can use stable executable names.

## Integration Points
This test integrates with the harness setup step that prepares `allexec32`/`allexec64` symlinks or wrappers. It exercises Valgrind behavior across exec boundaries, including whether tracing continues with the new executable and whether argv/environment are passed correctly. It is registered as `allexec` in the MIPS64 `Makefile.am`, with an extra CFLAGS warning suppression for nonnull diagnostics.

## Risks
If prerequisite links are missing, child execs fail and output shifts to `perror` paths. `wait(&status)` accepts any child, but this test only creates one child at a time; adding concurrency would make the macro unsafe. The child calls `perror` after failed exec but does not explicitly `_exit`, so any future code after the macro body would need care.

## Test/Build Signals
Passing output includes driver lines for both `./allexec32` and `./allexec64`, multiple `program exec-ed:` lines showing argv variants, and `child exited` after each forked exec. Failures show `cannot fork`, `exec failed`, `error waiting child`, or missing architecture-link setup.
