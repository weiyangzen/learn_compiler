# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/msgtest.c

## Purpose
System V message queue integration test covering queue creation, metadata, sender/receiver exchange, acknowledgements, and cleanup.

## Important APIs/Data Structures
Important API calls and families: `sigemptyset`, `sigaction`, `sigsuspend`, `waitpid`, `fork`, `getpid`, `msgget`, `msgsnd`, `msgrcv`, `msgctl`, `ftok`, `exit`.
Key functions in this file: `main`, `sigsys_handler`, `sigchld_handler`, `cleanup`, `print_msqid_ds`, `receiver`.
Data structures: `struct msqid_ds`, `struct test_mymsg`, `struct sigaction`.
Notable file-scope state: `const char *TCID = "msgtest"`, `int TST_TOTAL = 31`, `const char *m1_str = "California is overrated."`, `const char *m2_str = "The quick brown fox jumped over the lazy dog."`, `int	sender_msqid = -1`, `pid_t	child_pid`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
LTP-style `setup`/`cleanup` functions install handlers, create temporary state, and remove files/directories before `tst_exit`.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.
The IPC path creates the object, coordinates peers where needed, checks data/metadata through control calls, and removes the object during cleanup.
Signal handling participates in validation, either to observe child termination, recover from deliberate faults, or inspect inherited dispositions.

## Dependencies
Local includes: `"test.h"`, `"usctest.h"`.
System includes: `<sys/param.h>`, `<sys/ipc.h>`, `<sys/msg.h>`, `<sys/wait.h>`, `<err.h>`, `<errno.h>`, `<signal.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<time.h>`.
Important defines/macros visible here: `MESSAGE_TEXT_LEN`, `MTYPE_1`, `MTYPE_1_ACK`, `MTYPE_2`, `MTYPE_2_ACK`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.
Targets Cygwin System V IPC behavior and its interaction with fork, signal, and cleanup paths.

## Risks
Timing assumptions can be flaky on loaded systems, especially when sleeps or absolute timed waits are used for synchronization.
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.
System V IPC objects can persist after failed runs, contaminating later tests unless cleanup runs.

## Test/Build Signals
Pass/fail is reported through LTP-style `TPASS`, `TFAIL`, or `TBROK` messages before `tst_exit`.
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
