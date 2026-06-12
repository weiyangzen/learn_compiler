# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/wait401.c

## Purpose
Checks that `wait4()` can wait for a specific child pid and fill the status/resource-usage path without error.

## Important APIs/Data Structures
Important API calls and families: `wait4`, `fork`, `malloc`, `free`, `exit`.
Key functions in this file: `main`, `setup`, `cleanup`.
Data structures: `struct rusage`.
Notable file-scope state: `int TST_TOTAL = 1`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
LTP-style `setup`/`cleanup` functions install handlers, create temporary state, and remove files/directories before `tst_exit`.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.

## Dependencies
Local includes: `"test.h"`, `"usctest.h"`.
System includes: `<errno.h>`, `<sys/types.h>`, `<sys/resource.h>`, `<sys/wait.h>`.
Important defines/macros visible here: `_USE_BSD`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.
Uses LTP-compatible `TEST(...)`, `TEST_RETURN`, `TEST_ERRNO`, `tst_resm`, `tst_brkm`, and `tst_exit` conventions.

## Risks
Timing assumptions can be flaky on loaded systems, especially when sleeps or absolute timed waits are used for synchronization.
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.

## Test/Build Signals
Pass/fail is reported through LTP-style `TPASS`, `TFAIL`, or `TBROK` messages before `tst_exit`.
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
