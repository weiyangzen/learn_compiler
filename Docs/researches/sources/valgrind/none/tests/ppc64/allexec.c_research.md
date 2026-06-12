# Research: sources/valgrind/none/tests/ppc64/allexec.c

## Purpose

`allexec.c` is a small process-control regression test for executing ppc64 binaries through multiple `exec` forms. In driver mode it forks children and execs `./allexec32` and `./allexec64`; in child mode it prints the arguments it was invoked with. The intent is to verify that Valgrind tracks exec transitions consistently across same-arch and bi-arch test links.

## Important APIs and Data Structures

- `S(...)` wraps `fprintf(stdout, ...)` followed by `fflush(stdout)` so parent and child output is flushed in deterministic order.
- `FORKEXECWAIT(exec_call)` forks, runs a supplied exec expression in the child, reports exec failure with `perror`, waits for the child in the parent, and prints `child exited`.
- `test_allexec(char *exec)` exercises `execlp()` with no extra arguments, `execlp()` with two constant arguments, and `execve()` with `environ`.
- `extern char **environ` supplies the current process environment to `execve()`.
- `main()` switches between driver behavior and argument-printing behavior based on the single argument `exec`.

## Control Flow

When invoked as `allexec exec`, `main()` announces and tests `./allexec32`, then announces and tests `./allexec64`. Each target path is executed three ways by `test_allexec()`: no extra arguments, two fixed arguments, and `execve()` with an explicit `argv` array. The child path uses the supplied exec call, and if that call returns, emits an exec failure message. The parent waits for exactly that child and reports completion. Any invocation other than the single `exec` argument simply prints `program exec-ed:` followed by all received arguments.

## Dependencies

The file uses POSIX process APIs from `unistd.h` and `sys/wait.h`, standard I/O, string comparison, and the process environment. It depends on prerequisite setup described in the file comment: `allexec32` and `allexec64` links must exist before the test is run. On single-architecture builds those links can point to the same executable; on bi-arch builds they represent the 32-bit and 64-bit variants.

## Integration Points

`Makefile.am` lists `allexec` in `check_PROGRAMS` and gives it `allexec_CFLAGS` with the common 64-bit flags plus a nonnull-warning suppression. The test integrates with Valgrind's exec handling because every successful child replaces its image before printing arguments, forcing the harness to observe the exec boundary and the new program arguments.

## Risks

The test assumes `fork()`, `wait()`, `execlp()`, and `execve()` are available and behave with POSIX semantics. Output order would be unstable without explicit flushing. The `execve()` branch deliberately supplies a non-null `argv` because the comment notes Solaris rejects a null `argv`; changing that would reduce portability. If prerequisite links are missing, the child reports exec failure and the parent still prints `child exited`, so stderr/stdout expectations must distinguish setup failure from successful exec output.

## Test/Build Signals

Build success requires the ppc64 test flags from `Makefile.am` and standard process headers. Runtime success is visible through argument lines from execed children and `child exited` lines after each forked exec attempt. The important behavioral signal is that both `./allexec32` and `./allexec64` are reached through all three exec call shapes without unexpected wait or exec errors.
