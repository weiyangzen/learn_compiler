# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/sigchld.c

## Purpose
Checks that a SIGCHLD handler installed before `fork()` runs when the child exits.

## Important APIs/Data Structures
Important API calls and families: `fork`, `signal`, `exit`.
Key functions in this file: `handler`, `main`.
Notable file-scope state: `int no_signal_caught = 1`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.
Signal handling participates in validation, either to observe child termination, recover from deliberate faults, or inspect inherited dispositions.

## Dependencies
System includes: `<sys/types.h>`, `<unistd.h>`, `<signal.h>`, `<stdlib.h>`.

## Integration Points
Integrates as a standalone winsup API regression executable with pass/fail determined by process exit status.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.

## Test/Build Signals
The test/build signal is zero process exit for success and nonzero exit or diagnostic output for failure.
