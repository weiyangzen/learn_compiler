# Research: sources/valgrind/none/tests/arm/allexec.c

## Purpose
This ARM test validates exec-family handling, including switching through prepared `allexec32` and `allexec64` links in bi-arch setups. It also provides a simple argv-printing mode for child executions.

## Important APIs/Data Structures
`S(...)` prints and flushes stdout. `FORKEXECWAIT(exec_call)` forks, runs an exec call in the child, and waits in the parent. `test_allexec(char *exec)` tries `execlp()` with no extra args, `execlp()` with two constant args, and `execve()` with `environ`.

## Control Flow
If invoked as `allexec exec`, `main()` announces and tests `./allexec32`, then announces and tests `./allexec64`. Otherwise it prints `program exec-ed:` followed by all argv values.

## Dependencies
The file depends on POSIX process APIs from `<unistd.h>` and `<sys/wait.h>`, `environ`, and the test harness preparation step that creates `allexec32` and `allexec64` links.

## Integration Points
`arm/Makefile.am` includes `allexec` in `check_PROGRAMS` and gives it `@FLAG_W_NO_NONNULL@` via `allexec_CFLAGS`. The comments mention an external `allexec_prepare_prereq` prerequisite step.

## Risks
Failure modes include missing prepared links, fork/exec restrictions, or environment differences. The macro reports errors with `perror` but keeps parent control flow simple, so expected stderr handling matters.

## Test/Build Signals
Expected stdout shows parent announcements, child argv printouts, and `child exited` markers. Build success requires normal POSIX headers and fork/exec support.
