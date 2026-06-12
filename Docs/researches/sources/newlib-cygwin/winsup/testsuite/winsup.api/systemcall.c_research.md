# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/systemcall.c

## Purpose
Checks `system()` behavior in both parent and forked child contexts, including stderr capture from a child pipe.

## Important APIs/Data Structures
Important API calls and families: `waitpid`, `fork`, `read`, `open`, `close`, `pipe`, `dup2`, `system`, `exit`.
Key functions in this file: `main`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.
Filesystem state is deliberately created and mutated; expected errno values and cleanup order are part of the behavior under test.

## Dependencies
System includes: `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<fcntl.h>`, `<errno.h>`, `<string.h>`, `<sys/wait.h>`.

## Integration Points
Integrates as a standalone winsup API regression executable with pass/fail determined by process exit status.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.

## Test/Build Signals
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
