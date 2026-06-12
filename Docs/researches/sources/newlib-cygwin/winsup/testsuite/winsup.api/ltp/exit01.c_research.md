# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/exit01.c

## Purpose

This test verifies that a child process calling `exit(1)` reports the expected exit status to the waiting parent and is not reported as signal-terminated.

## Important APIs/Data Structures

The test uses `fork`, `exit`, `wait`, raw wait-status arithmetic, `sleep`, and LTP macros. Variables `sig`, `exno`, `nsig`, and `nexno` hold expected and observed status components.

## Control Flow

Each iteration forks. The child immediately calls `exit(exno)` with `exno = 1`. The parent waits, checks that the returned pid matches, derives signal and exit code from `status`, and reports pass if both match expectations.

## Dependencies

It depends on fork/wait support and conventional wait status layout. The code uses arithmetic instead of `WIFEXITED`/`WEXITSTATUS`.

## Integration Points

This checks Cygwin's process exit status propagation through the wait API and LTP fork-aware cleanup.

## Risks

The comment labels `pid == 0` as parent, but that branch is the child. `rval` is not reset inside the loop after failures, so one failure can affect subsequent iterations. Raw wait-status decoding is less portable than standard macros.

## Test/Build Signals

Passing output is `exit() test PASSED`, meaning the parent observed the expected pid, no terminating signal, and exit number `1`.
