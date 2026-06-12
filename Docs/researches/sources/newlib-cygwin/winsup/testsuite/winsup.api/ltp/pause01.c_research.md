# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/pause01.c

## Purpose
Verifies that `pause(2)` blocks until interrupted and then returns `-1` with `errno == EINTR`.

## Important APIs/Data Structures
Uses `exp_enos[] = { EINTR, 0 }`, a simple `go(int sig)` alarm handler, `TEST(pause())`, `signal(SIGALRM, go)`, and `alarm(1)`.

## Control Flow
After setup, each loop installs the alarm handler, schedules a one-second alarm, and calls `pause()`. The expected path is `TEST_RETURN == -1`, errno logged as `EINTR`, and a pass result under functional testing.

## Dependencies
Depends on signals, alarms, `pause`, `errno`, and LTP harness macros.

## Integration Points
Provides signal-interruption coverage in the winsup API LTP tests and relies on harness signal setup for unexpected signals while overriding `SIGALRM` locally.

## Risks
Timing and signal delivery are central. If another handler consumes `SIGALRM`, or if the process receives a different signal first, the errno expectation can fail.

## Test/Build Signals
Passing output reports `pause()` returned `-1` with `EINTR`. Build requires signal and alarm APIs.
