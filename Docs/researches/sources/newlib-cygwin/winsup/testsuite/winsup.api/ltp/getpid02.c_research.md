# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/getpid02.c

## Purpose

`getpid02.c` functionally verifies `getpid(2)` by comparing the parent's recorded PID with `getppid()` observed in a forked child.

## Important APIs/Data Structures

- Source `TCID` is `"getpid01"` while the filename is `getpid02.c`; `TST_TOTAL=1`.
- Variables `proc_id`, `pproc_id`, and `pid` track parent PID, child's parent PID, and fork result.
- Main calls: `TEST(getpid())`, `fork()`, and child-side `getppid()`.

## Control Flow

The test records the current process ID via `getpid`. In functional-test mode it forks. The child calls `getppid()` and compares it with the saved parent `proc_id`, reporting pass if they match and failure otherwise, then exits. The parent path does not deeply wait/inspect in the visible main flow, relying on harness/process behavior after the fork. Without functional testing, a successful `getpid()` call is enough.

## Dependencies

The file depends on forked process relationships, `getpid`, `getppid`, and LTP harness support.

## Integration Points

It integrates PID retrieval with Cygwin fork semantics: the child must see the correct parent PID after fork.

## Risks

The source `TCID` mismatch can mislabel results. Parent/child synchronization is minimal, so output ordering can vary. If the parent exits before the child checks `getppid()`, reparenting could affect the result, though the intended flow keeps the parent alive through the loop.

## Test/Build Signals

`TPASS` in functional mode means child `getppid()` matched the parent's saved `getpid()`. `TFAIL` indicates fork failure or PID relationship mismatch. Build requires fork, `getpid`, `getppid`, and LTP symbols.
