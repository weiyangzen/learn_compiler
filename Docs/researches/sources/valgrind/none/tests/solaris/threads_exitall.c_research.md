# Research: sources/valgrind/none/tests/solaris/threads_exitall.c

## Purpose
Tests that `exit(0)` called from a non-main pthread terminates the entire process rather than allowing main to join and continue.

## Important APIs/Data Structures
`pthread_create`, `pthread_join`, `sleep`, and `exit` are the relevant APIs.

## Control Flow
`main` starts a worker, then joins it. The worker sleeps until main blocks in join, calls `exit(0)`, and the code after join should never run.

## Dependencies
Depends on pthreads and process-wide exit semantics.

## Integration Points
Targets Valgrind thread lifecycle handling for process termination from a worker thread.

## Risks
If `exit` only terminates the calling thread under Valgrind, the program prints `Thread joined` and returns failure. Timing depends on the two-second sleep being long enough for main to block.

## Test/Build Signals
Expected runtime result is process exit 0 with no `Thread joined` message.
