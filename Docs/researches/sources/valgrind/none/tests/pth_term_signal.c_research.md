# Research: sources/valgrind/none/tests/pth_term_signal.c

## Purpose
This test verifies that a process with all signals blocked in the parent can still have a forked child terminated by `SIGTERM` when a child thread unblocks signals.

## Important APIs/data structures
Both `main()` and `slavethread()` manipulate a full `sigset_t`. The parent records `childpid` and inspects `waitpid` status with `WIFSIGNALED` and `WTERMSIG`.

## Control flow
`main()` blocks all signals, forks, and in the parent sends `SIGTERM` to the child then waits. The child creates `slavethread`, whose first action is to unblock all signals and then sleep forever. The parent asserts the child died from `SIGTERM`.

## Dependencies
The file depends on POSIX threads, signal masks, `fork`, `kill`, `waitpid`, and wait-status macros.

## Integration points
It exercises Valgrind signal-mask inheritance across fork, thread-specific unblocking in the child, and process termination reporting.

## Risks
There is a race: the parent sends `SIGTERM` immediately after fork, possibly before the child thread unblocks signals. The intended behavior relies on process-level pending signal delivery once unblocked.

## Test/build signals
Expected stderr includes `Signal 15`, and assertions must pass. Assertion failure or hang indicates signal mask or termination accounting problems.
