# Research: sources/valgrind/none/tests/arm64/allexec.c

## Purpose

`allexec.c` is an ARM64 Valgrind test program for exercising `exec` system-call paths. When invoked with the single argument `exec`, it runs prepared `./allexec32` and `./allexec64` links through several exec-family calls. Otherwise, it prints the program name and arguments it was executed with. The test is designed to work in bi-arch and single-arch setups after prerequisite links have been prepared.

## Important APIs and Data Structures

- `extern char **environ` supplies the current environment to `execve`.
- `S(...)` wraps `fprintf(stdout, ...)` and `fflush(stdout)` so parent/child output is emitted promptly and in a predictable order.
- `FORKEXECWAIT(exec_call)` forks, runs the supplied exec call in the child, reports exec failure with `perror`, waits in the parent, and prints `child exited`.
- `test_allexec(char *exec)` invokes three exec variants for the supplied path: `execlp` with no extra arguments, `execlp` with two constant arguments, and `execve` with an explicit minimal `argv`.

## Control Flow

`main()` checks for exactly one argument equal to `exec`. In that mode it announces and tests `./allexec32`, then announces and tests `./allexec64`. For each target executable, `test_allexec()` performs three fork/exec/wait cycles. The child process should replace itself and then run this same program in non-`exec` mode, printing its arguments.

If `main()` is called with no arguments or with any argument list other than the single `exec` marker, it prints `program exec-ed:` followed by all `argv` entries and exits. This branch is what the execed child processes normally execute.

## Dependencies

The file uses standard/POSIX headers for assertions, output, string comparison, process types, `fork`, `exec*`, `wait`, and `perror`. It depends on prepared filesystem links named `allexec32` and `allexec64` in the current working directory. The comment states those are made by `allexec_prepare_prereq`, with both links potentially pointing to the same executable on single-arch builds.

## Integration Points

The program is listed in `arm64/Makefile.am` as an unconditional `check_PROGRAMS` target with `allexec_CFLAGS` adding `@FLAG_W_NO_NONNULL@`. It integrates with the test harness through setup that creates the architecture-specific links and through stdout comparison. It helps Valgrind validate process replacement, argument propagation, environment passing, and 32/64-bit exec transitions where supported.

## Risks

The macro does not call `_exit()` after a failed child exec, so a child that cannot exec will continue after `perror` unless process flow reaches the end of the macro/body; the expected harness likely treats any such output as failure. Output ordering depends on fork/wait and explicit flushing, so removing `fflush` would risk nondeterminism. The test assumes relative paths `./allexec32` and `./allexec64` exist before execution. Platform differences in `execve` argument requirements are partially handled by passing a non-NULL `argv`.

## Test/Build Signals

Build success confirms POSIX process APIs are available. Runtime success in exec mode should show announcements for `allexec32` and `allexec64`, child `program exec-ed:` lines for each exec variant, and `child exited` after each wait. Harness success depends on prerequisite link setup and exact stdout matching.
