# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/kill03.c

## Purpose
This negative test verifies that `kill()` rejects an invalid signal number and reports `EINVAL`.

## Important APIs/Data Structures
The test uses `fork`, `pause`, `kill`, `waitpid`, and LTP's `TEST` and errno macros. `TEST_SIG` is defined as `2000`, intentionally outside the valid signal range. `exp_enos` lists `EINVAL`.

## Control Flow
Each loop iteration forks a child that pauses. The parent sleeps briefly, calls `TEST(kill(pid, TEST_SIG))`, then kills the child with `SIGKILL` and waits for it. The test fails if `kill` did not return `-1`. Functional mode logs `TEST_ERRNO` and passes only when it is `EINVAL`.

## Dependencies
The file depends on POSIX signal validation and wait semantics plus LTP harness headers. It assumes signal number `2000` is invalid for the target environment.

## Integration Points
The test validates Cygwin's argument checking path for `kill`, separate from permission or process-existence failures.

## Risks
The failure path uses a malformed `tst_brkm` expression in the source around the unexpected return case, which may be fragile at compile time. The child cleanup path depends on the follow-up `SIGKILL` succeeding after the invalid-signal call.

## Test/Build Signals
Expected pass is `kill(pid, 2000)` returning `-1` with `errno == EINVAL`. Build requires signal constants, wait macros, and LTP errno logging support.
