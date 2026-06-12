# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/alarm03.c

## Purpose

This SGI-derived test verifies alarm inheritance semantics across `fork`. After the parent schedules `alarm(100)`, the child is expected to have no pending alarm, while the parent should still have a remaining alarm value.

## Important APIs/Data Structures

The test uses `alarm`, `fork`, `exit`, `signal`, `SIGALRM`, and LTP harness macros. The `trapper` handler re-installs itself. `TCID` is `alarm03` and `TST_TOTAL` is one logical fork scenario.

## Control Flow

Each iteration schedules `alarm(100)` and forks. The child calls `alarm(0)` and passes only if it returns `0`. The parent increments `Tst_count`, cancels its alarm, and passes only if the returned remaining time is greater than `0` and not greater than `100`.

## Dependencies

It depends on working `fork`, process-local interval timer semantics, and signal handling. `tst_sig(FORK, ...)` configures harness cleanup for forked execution.

## Integration Points

This test checks Cygwin's process creation logic for clearing child alarm state while preserving the parent's pending alarm.

## Risks

The parent does not explicitly wait for the child in the shown control flow, so child cleanup and result timing can be harness-sensitive. Scheduler delays could reduce the parent remaining value but should not make it zero in normal conditions.

## Test/Build Signals

Passing behavior is a child `alarm(0)` return of `0` and a parent `alarm(0)` return in `1..100`. A nonzero child return indicates inherited alarm state; a zero parent return indicates lost or prematurely expired parent timer state.
