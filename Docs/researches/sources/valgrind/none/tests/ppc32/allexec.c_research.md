# Research: sources/valgrind/none/tests/ppc32/allexec.c

## Purpose

`allexec.c` tests multiple exec syscall paths in the ppc32 test suite, including bi-arch handoff between `allexec32` and `allexec64` helper links.

## Important APIs and Data Structures

- `S(...)` prints to stdout and flushes immediately.
- `FORKEXECWAIT(exec_call)` forks, runs an exec expression in the child, waits in the parent, and reports child completion.
- `test_allexec(char *exec)` runs `execlp` with no extra arguments, `execlp` with two constant arguments, and `execve` with an explicit `argv` plus `environ`.
- `extern char **environ` supplies the environment for `execve`.

## Control Flow

With a single `exec` argument, `main` announces and tests `./allexec32`, then announces and tests `./allexec64`. Without that mode, it prints `program exec-ed:` followed by its arguments. Each exec attempt is isolated in a forked child so the parent can continue testing the remaining exec forms.

## Dependencies

The test depends on POSIX `fork`, `wait`, `execlp`, `execve`, and `perror`. It requires prerequisite setup that creates `allexec32` and `allexec64` links, as described in the source comment. It also depends on stdout flushing to keep harness output ordered.

## Integration Points

This ppc32 variant integrates with Valgrind's exec tests and bi-arch setup machinery. It exercises Valgrind state preservation, syscall argument handling, environment forwarding, and child process tracking across exec.

## Risks

If prerequisite links are missing, child processes will print `exec failed` rather than validating exec behavior. The macro does not make failed child execs exit immediately after `perror`, so child fall-through behavior must be considered when diagnosing output. Bi-arch behavior differs between single-arch and dual-arch builds.

## Test and Build Signals

Successful runs show parent announcements for `allexec32` and `allexec64`, `program exec-ed:` lines from children, and `child exited` after each wait. Build success requires standard Unix process headers and the ppc32 CFLAGS from `Makefile.am`.
