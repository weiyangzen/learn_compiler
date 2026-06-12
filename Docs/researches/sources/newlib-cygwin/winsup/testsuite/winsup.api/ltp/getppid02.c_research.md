# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/getppid02.c

## Purpose
This file is an LTP-style Cygwin API test for the basic behavior of `getppid()`. It verifies that a newly forked child observes the PID of the process that called `fork()` as its parent PID.

## Important APIs/Data Structures
The test uses `parse_opts`, `TEST`, `TEST_LOOPING`, `STD_FUNCTIONAL_TEST`, `tst_resm`, `tst_brkm`, `TEST_CLEANUP`, and `tst_exit` from the local LTP harness. Its important globals are `TCID`, `TST_TOTAL`, and `Tst_count`. The only process data tracked locally is `pid`, the fork result, and `ppid`, the parent's `getpid()` value captured before forking.

## Control Flow
`main` parses common LTP options, runs `setup`, then loops under `TEST_LOOPING`. Each iteration stores the current process PID, forks, and has the child call `TEST(getppid())`. The child fails if the syscall returns a negative value, otherwise it compares `TEST_RETURN` with the saved parent PID when functional testing is enabled. The parent waits for the child and then exits, so only one forked test path completes a given iteration.

## Dependencies
The file depends on `<sys/wait.h>`, `<errno.h>`, and the LTP headers `test.h` and `usctest.h`. Runtime behavior depends on working `fork`, `wait`, `getpid`, and `getppid` support in the Cygwin process layer.

## Integration Points
The test integrates with the winsup API testsuite through LTP globals and result macros. It validates Cygwin's parent-process bookkeeping as observed through POSIX process APIs.

## Risks
The `TCID` and comment name say `getppid01` while the file is named `getppid02.c`, which can confuse result attribution. The parent exits immediately after waiting, so repeated loop semantics rely on the harness and forked process behavior. A fork failure is treated as a broken test, not a syscall failure.

## Test/Build Signals
A pass is reported when the child sees `getppid()` equal to the saved parent PID, or when the call succeeds with functional checks disabled. Build requires the LTP harness headers and a C library environment exposing POSIX process functions.
