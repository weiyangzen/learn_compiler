# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fork03.c

## Purpose

`fork03.c` strengthens basic fork validation by requiring that the PID returned by `fork()` in the parent equals the PID returned by `getpid()` in the child.

## Important APIs/Data Structures

- `TCID="fork03"` and `TST_TOTAL=1`.
- Variables `pid1`, `pid2`, `status`, and `child_pid` represent fork result, wait result, wait status, and child's self-observed PID.
- APIs include `fork`, `getpid`, `wait`, `WEXITSTATUS`, `exit`, and LTP harness functions.

## Control Flow

The test parses options, sets up fork-aware signal handling, and loops. On each iteration it calls `fork()`. The child obtains `getpid()` and compares it with the inherited `pid1` value, expecting `pid1 == 0` in the child branch; then it exits success or failure. The parent logs the child PID returned by `fork()`, waits, compares the waited PID with `pid1`, checks whether the child exited with success, and reports pass only if both checks hold.

## Dependencies

This file depends on POSIX process identity semantics, wait status handling from `<sys/wait.h>`, and LTP `parse_opts`, `TEST_LOOPING`, `tst_resm`, and `tst_exit`.

## Integration Points

It directly validates the Cygwin fork return contract and child process identity as observed by parent and child. It is a standalone winsup API executable.

## Risks

The source relies on inherited variable state to decide child behavior. Wait handling assumes the direct child is the one reaped. The report granularity is coarse: many child-side identity failures are folded into child exit failure in the parent.

## Test/Build Signals

Passing requires successful fork, matching wait PID, and child exit status zero. A fork error is `TBROK`; PID mismatch or nonzero child exit is `TFAIL`. Build requires `fork`, `getpid`, `wait`, and LTP harness symbols.
