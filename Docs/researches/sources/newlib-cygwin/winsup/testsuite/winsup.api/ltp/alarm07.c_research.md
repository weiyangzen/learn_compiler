# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/alarm07.c

## Purpose

Despite the source comments and `TCID` naming this as `alarm03`, this file is the IBM-ported alarm/fork functional test in the `alarm07.c` slot. It verifies that a child created after `alarm(time_sec)` does not receive the parent's pending alarm.

## Important APIs/Data Structures

The test uses `alarm`, `fork`, `sleep`, `wait`, `signal`, and a global `almreceived` counter set by `sigproc`. `time_sec` is `3` and `sleep_time` is `5`, making signal delivery observable if the alarm is inherited.

## Control Flow

Each iteration schedules a three-second alarm and forks. Both processes sleep five seconds. In functional mode, the child passes if `almreceived` remains zero. The parent waits for the child and reports no additional functional assertion.

## Dependencies

It depends on `fork`, `wait`, signal delivery, and the LTP harness. It uses `tst_sig(FORK, ...)` and requires wall-clock sleeping.

## Integration Points

This complements `alarm03.c` by validating signal non-delivery in the child rather than inspecting `alarm(0)` return values. It targets Cygwin's fork-time timer state reset.

## Risks

The filename/TCID mismatch can confuse dashboards. The fixed sleeps make the test slow and timing-sensitive. If `fork` fails, the code reports failure but can continue into parent-like logic because there is no immediate break after the failure branch.

## Test/Build Signals

A passing child observes no `SIGALRM` after five seconds. Failure means the alarm request survived into the child or signal handling behaved unexpectedly.
