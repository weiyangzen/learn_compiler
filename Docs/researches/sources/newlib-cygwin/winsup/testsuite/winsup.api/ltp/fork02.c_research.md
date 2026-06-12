# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fork02.c

## Purpose

`fork02.c` checks the minimal parent/child split for `fork()`: the child should exit normally and the parent should receive a positive PID from `wait()`.

## Important APIs/Data Structures

- `TCID="fork02"` and `TST_TOTAL=1`.
- Local variables `pid1`, `pid2`, and `status` track fork and wait results.
- APIs under test or support: `fork`, `_exit`, `wait`, `WIFEXITED`-style status interpretation through raw status logging, and LTP result macros.

## Control Flow

After parsing options and setup, the loop calls `fork()`. A fork error breaks the test as `TBROK`. The child logs that it is inside the child path and exits with `_exit(0)`. The parent logs its path, waits for any child, logs the wait status, and passes if the waited PID is positive. Otherwise it fails the single test case. Cleanup emits harness diagnostics and exits.

## Dependencies

The file depends on `<sys/wait.h>`, process creation semantics, signal handling through `tst_sig(FORK, ...)`, and the LTP harness.

## Integration Points

This is a simple fork/wait smoke test in the winsup API LTP subset. It validates that Cygwin can create a child and reap it under harness control.

## Risks

The assertion is intentionally weak: it checks `wait()` returned a positive PID, not that it equals `pid1`. It does not verify exit status beyond logging. If another child unexpectedly exists in the process, `wait()` could reap that child instead, though the test normally runs in isolation.

## Test/Build Signals

Runtime `TPASS` means the parent received a positive PID from `wait()`. Fork failure is `TBROK`; nonpositive wait result is `TFAIL`. Build requires fork/wait support and the LTP harness headers.
