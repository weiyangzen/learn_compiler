# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/execvp01.c

## Purpose

This `execvp(2)` smoke test forks a child and invokes `execvp("/usr/bin/test", args)`, covering vector-style arguments through the PATH-search exec interface.

## Important APIs/Data Structures

`args` is a null-terminated argument vector containing `"/usr/bin/test"`. The file uses `fork`, `execvp`, `waitpid`, `WIFEXITED`, `WEXITSTATUS`, `exit`, and LTP harness state including `Tst_nobuf`.

## Control Flow

Setup creates a temp directory and configures fork-aware cleanup. Each iteration forks; the child calls `execvp` and exits with `errno` if it returns. The parent waits and reports pass when the child exited normally.

## Dependencies

It depends on process creation/replacement, `/usr/bin/test`, wait status macros, and the LTP harness. Because the file argument contains a slash, PATH search is bypassed despite using `execvp`.

## Integration Points

This validates the Cygwin `execvp` wrapper path enough to ensure it can launch a standard executable from a forked child.

## Risks

Normal child exit is not proof that exec succeeded because the child exits normally after failure too. The test does not verify exit code, argv semantics, or PATH search.

## Test/Build Signals

As written, pass means `waitpid` reports `WIFEXITED`. Failures are limited to fork failure or abnormal child termination.
