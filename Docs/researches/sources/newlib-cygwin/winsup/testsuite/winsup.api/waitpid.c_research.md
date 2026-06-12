# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/waitpid.c

## Purpose
Small regression test that forks a child and requires `waitpid(pid, NULL, 0)` to return that exact child pid.

## Important APIs/Data Structures
Important API calls and families: `waitpid`, `fork`, `exit`.
Key functions in this file: `main`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.

## Dependencies
System includes: `<stdio.h>`, `<sys/wait.h>`, `<errno.h>`, `<unistd.h>`, `<stdlib.h>`.

## Integration Points
Integrates as a standalone winsup API regression executable with pass/fail determined by process exit status.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.

## Test/Build Signals
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
