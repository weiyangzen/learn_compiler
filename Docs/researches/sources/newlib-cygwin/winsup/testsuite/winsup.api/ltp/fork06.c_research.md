# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fork06.c

## Purpose

`fork06.c` stress-loops simple `fork()` and `wait()` behavior. It repeatedly creates a child that exits immediately and verifies the parent can reap the expected child PID.

## Important APIs/Data Structures

- `TCID="fork06"` and `TST_TOTAL=1`.
- Counters `i`, `succeed`, and `fail` summarize attempts.
- Variables `pid`, `childpid`, and `status` track each fork/wait pair.
- APIs include `fork`, `_exit`, `wait`, and LTP result reporting.

## Control Flow

The test parses standard options, sets up fork-aware signal handling, and enters the harness loop. Inside each iteration, it performs a bounded series of fork attempts. Each child exits with `_exit(0)`. The parent waits and compares the PID returned by `wait()` against the PID returned by `fork()`, incrementing success or failure counts and reporting mismatches. After the series it logs tries, successes, failures, and probes for unexpected leftover children with another `wait()`.

## Dependencies

The file depends on reliable fork/wait pairing, `<sys/wait.h>`, signal setup via `tst_sig(FORK, ...)`, and the LTP harness.

## Integration Points

It is a lightweight process-creation stability test for the winsup runtime. It exercises repeated fork/reap cycles rather than a single fork contract.

## Risks

The test can be sensitive to system process limits and scheduling load. It reports summary information but may not convert every accumulated failure into a final hard failure. The final extra `wait()` assumes no unrelated child processes exist.

## Test/Build Signals

Passing individual iterations require `wait()` to return the just-forked child's PID. Informational logs show total attempts and leftover-child status. Build requires fork/wait and LTP headers.
