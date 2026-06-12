# Research: sources/valgrind/none/tests/pth_self_kill.c

## Purpose
This regression test covers bugs 409141 and 409367 involving a pthreaded process killing itself or another thread with a selected signal.

## Important APIs/data structures
`parent_thr` stores the initial thread. Worker `t()` sleeps for a long time and should not print its failure line. `handler_15()` joins `parent_thr` and exits `2` when signal 15 is handled.

## Control flow
`main()` installs a custom handler for signal 15, parses `SIGNALNR`, starts a sleeping worker, and after one second either sends the signal to the worker via `pthread_kill` or raises it in the current thread. Optional `sleepafterkill` waits after the send.

## Dependencies
It depends on POSIX threads, `sigaction`, `pthread_kill`, `raise`, `sleep`, and command-line arguments.

## Integration points
The file tests Valgrind's handling of thread-directed and self-directed terminating signals, especially avoiding hangs or loops in signal teardown paths.

## Risks
Expected behavior varies with command-line signal number and options; the `.vgtest` file must define the intended invocation. Signal 15 has special behavior due to the handler.

## Test/build signals
Success is defined by the harness invocation, typically termination rather than normal output. Printing the worker error, hanging, or looping signals regression.
