# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/execlp01.c

## Purpose

This `execlp(2)` smoke test forks a child and calls `execlp("/usr/bin/test", "/usr/bin/test", NULL)`, covering the list-argument PATH-search exec variant.

## Important APIs/Data Structures

The test uses `fork`, `execlp`, `waitpid`, `WIFEXITED`, `WEXITSTATUS`, `exit`, `Tst_nobuf`, and LTP signal/cleanup helpers.

## Control Flow

Setup creates a temporary directory and disables buffered test output. Each loop forks. The child invokes `execlp`; if the call returns, it exits with `errno`. The parent waits and passes on normal child exit.

## Dependencies

It depends on `/usr/bin/test` existing and being executable, fork/wait support, and Cygwin's exec path handling. Because the path contains a slash, PATH search is not the main behavior despite using `execlp`.

## Integration Points

This provides winsup coverage for the `execlp` wrapper and process replacement via a standard system utility.

## Risks

The test can pass when `execlp` fails because any normal child exit satisfies `WIFEXITED`. It does not validate the exit status or prove the image was replaced. The hard-coded `/usr/bin/test` path is environment-sensitive.

## Test/Build Signals

Runtime success is reported when the child exits normally. Stronger validation would require `WEXITSTATUS(status) == 0`, but this file does not enforce it.
