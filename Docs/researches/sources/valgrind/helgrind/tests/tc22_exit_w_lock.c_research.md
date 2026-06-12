# Research: sources/valgrind/helgrind/tests/tc22_exit_w_lock.c

## Purpose
This test verifies Helgrind reports threads exiting while holding locks across normal join, detached thread exit, and parent abort paths.

## Important APIs/Data Structures
Global mutexes `mxC1`, `mxC2`, `mxC2b`, and `mxP` represent locks held by different threads at exit. `child_fn1()` locks one mutex and returns; `child_fn2()` locks two, detaches itself, and returns.

## Control Flow
`main()` starts the detached-lock child, sleeps, starts and joins the normal child, sleeps, locks `mxP`, then sends `SIGABRT` to itself.

## Dependencies
It depends on pthreads, sleep, assertions, and signals.

## Integration Points
`Makefile.am` excludes it on x86 Darwin because of known unwinder issues. Expected stderr variants cover architecture/OS differences.

## Risks
The test intentionally aborts, so exit status and stack unwinding are platform-sensitive. The sleep calls enforce diagnostic ordering.

## Test/Build Signals
Expected stderr reports lock-held-at-thread-exit cases for the child and parent paths.
