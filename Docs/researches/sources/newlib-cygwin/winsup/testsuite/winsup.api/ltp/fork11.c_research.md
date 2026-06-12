# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fork11.c

## Purpose

`fork11.c` verifies that repeated `wait()` calls return the PID of each child created by `fork()`. It is a compact repeated fork/wait identity test.

## Important APIs/Data Structures

- Source `TCID` is `"fork05"` despite the filename `fork11.c`; `TST_TOTAL=1`.
- Loop counter `i`, fork result `pid`, wait result `cpid`, and `status` drive the test.
- APIs include `fork`, `wait`, `exit`, signal setup, and LTP result functions.

## Control Flow

After option parsing and setup, the test enters `TEST_LOOPING`. It repeatedly forks children in a fixed count/limit. Each child exits immediately with status zero. The parent calls `wait(&status)` after each fork and compares the returned PID with the PID from `fork()`. Matching PIDs produce pass messages for that fork number; mismatches or fork errors produce failures. At the end it logs the number of processes forked and exits through cleanup.

## Dependencies

The file depends on POSIX fork/wait semantics, `<sys/wait.h>`, signal handling through `tst_sig(FORK, ...)`, and the LTP harness.

## Integration Points

It is a winsup API process-management regression test. It complements `fork02.c` and `fork03.c` by checking repeated child PID reporting through `wait()`.

## Risks

The legacy `TCID` mismatch can confuse aggregated results. The test assumes no other child is available to reap. It checks PID identity but does not deeply inspect wait status beyond successful child exit.

## Test/Build Signals

Per-child `TPASS` means `wait()` returned the expected child PID. `TFAIL` indicates fork failure or a mismatched wait PID. Informational logs show total fork count. Build requires fork/wait support and LTP headers.
