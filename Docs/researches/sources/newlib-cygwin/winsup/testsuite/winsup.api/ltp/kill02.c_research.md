# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/kill02.c

## Purpose
This is a multi-process functional test for `kill(0, SIGUSR1)`. It verifies that PID zero targets processes in the sender's process group and does not target processes in different process groups.

## Important APIs/Data Structures
The file uses `fork`, `kill`, `signal`, `alarm`, `sleep`, `read`, `write`, `pipe`, `fcntl`, and process-group manipulation. It defines four pipe pairs for parent/child signaling, global child PIDs (`pid1`, `pid2`, `pidA`, `pidB`), status markers such as `CHAR_SET_PASSED` and `SIG_CAUGHT`, and helper routines for parent and child roles.

## Control Flow
The original parent creates child 1 and child 2. Child 1 creates child A and child B. Child 1 and child A remain in the parent's process group and install `SIGUSR1` handlers that write to pipes. Child 2 and child B move to different process groups and should not receive `SIGUSR1`. The parent waits for setup markers, calls `TEST(kill(0, SIGUSR1))`, sleeps, then reads the pipes to decide two test items: expected recipients received the signal, and excluded processes did not.

## Dependencies
The test depends on LTP harness headers and POSIX process, signal, pipe, alarm, and process-group behavior. It also relies on nonblocking pipe reads and explicit cleanup signals.

## Integration Points
This is a deep integration test for Cygwin's signal broadcast semantics, process-group bookkeeping, fork inheritance, and wait/cleanup behavior.

## Risks
The test is highly timing-dependent, with fixed `SLEEP_TIME` and `TIMEOUT` constants. Signal handlers call pipe I/O and cleanup logic across multiple processes, so races or partial setup can produce broken results. The comments note `-t` and `-f` are not supported yet, though standard option parsing is still used.

## Test/Build Signals
Expected output contains two pass messages: one for delivery to processes in the group and one for nondelivery to selective processes outside the group. Build requires all helper routines and LTP symbols to link.
