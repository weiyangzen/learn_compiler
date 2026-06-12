# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/user_malloc.c

## Purpose
Tests that Cygwin/runtime startup and subprocess execution can use user-provided malloc/calloc/realloc/free overrides.

## Important APIs/Data Structures
Important API calls and families: `waitpid`, `fork`, `execl`, `getpid`, `malloc`, `calloc`, `realloc`, `free`, `exit`.
Key functions in this file: `cleanup`, `syncwithchild`, `main`, `is_valid`, `malloc`, `calloc`, `realloc`, `free`.
Notable file-scope state: `int Tst_count`, `const char *TCID = "malloc"`, `int TST_TOTAL = 2`, `int malloc_error = 0, realloc_error = 0, free_error = 0`, `int calloc_count = 0, malloc_count = 0, realloc_count = 0, free_count = 0`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
LTP-style `setup`/`cleanup` functions install handlers, create temporary state, and remove files/directories before `tst_exit`.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.

## Dependencies
Local includes: `"test.h"`, `"usctest.h"`.
System includes: `<stdlib.h>`, `<stdio.h>`, `<strings.h>`, `<errno.h>`, `<unistd.h>`, `<sys/wait.h>`.
Important defines/macros visible here: `tst_resm`, `tst_brkm`, `tst_exit`, `malloc`, `calloc`, `realloc`, `free`, `SIZE`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.

## Test/Build Signals
Pass/fail is reported through LTP-style `TPASS`, `TFAIL`, or `TBROK` messages before `tst_exit`.
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
