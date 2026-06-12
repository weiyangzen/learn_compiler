# Research: sources/valgrind/none/tests/pth_2sig.c

## Purpose
This pthread/signal stress test checks process termination when many threads are blocked in `pause()` and a child repeatedly sends `SIGTERM` to the parent process.

## Important APIs/data structures
It uses `pthread_create` for ten worker threads, `fork`, `kill`, `nanosleep`, `pause`, and `getpid`. `alittle` is a `timespec` representing a 0.01 second interval between signals.

## Control flow
Each worker loops forever in `pause()`. The parent creates workers, forks, and then also pauses forever. The child sleeps two seconds, then sends up to twenty `SIGTERM` signals to the parent pid before exiting.

## Dependencies
The test requires POSIX threads, process forking, Unix signal delivery, and wait-related headers even though the parent is expected to die rather than reap.

## Integration points
It integrates with Valgrind's thread scheduler and signal delivery logic. The scenario stresses delivery of a process-directed terminating signal while several threads are sleeping in signal-interruptible syscalls.

## Risks
The program is supposed to be killed; reaching the final diagnostic is failure. Timing is intentionally simple but still assumes two seconds is enough for thread creation.

## Test/build signals
The expected harness signal is termination by `SIGTERM`. A hang, normal exit, or printed `strange` diagnostic indicates a problem in signal routing or termination handling.
