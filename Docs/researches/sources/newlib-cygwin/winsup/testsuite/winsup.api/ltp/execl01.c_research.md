# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/execl01.c

## Purpose

This `execl(2)` smoke test forks a child and has the child call `execl("test", "test", NULL)`. The parent treats normal child exit as evidence that exec succeeded.

## Important APIs/Data Structures

The file uses `fork`, `execl`, `waitpid`, `WIFEXITED`, `WEXITSTATUS`, `exit`, `Tst_nobuf`, and LTP reporting macros. It does not use the `TEST` macro around `execl` because successful exec never returns.

## Control Flow

Setup creates a temp directory and warns that timing statistics are not produced. Each loop forks. The child calls `execl`; if it returns, the child exits with `errno`. The parent waits and reports pass when `WIFEXITED(status)` is true.

## Dependencies

It depends on fork/exec support and a resolvable executable named `test` relative to the child process context or PATH behavior for the exact `execl` path string.

## Integration Points

This checks winsup process replacement through the list-argument exec variant and the parent wait path used by the LTP harness.

## Risks

The parent does not inspect the child's exit code, so a failed `execl` followed by `exit(errno)` still satisfies `WIFEXITED` and can pass. The relative `"test"` path is environment-sensitive.

## Test/Build Signals

Build requires process-control headers and harness support. A robust pass signal would be normal execution of the target program; this file's actual pass signal is only normal child exit.
