# Research: sources/valgrind/none/tests/thread-exits.c

## Purpose
Stress-tests interaction between many pthread exits, queued real-time thread-death notifications, blocked main-thread syscalls, and stack growth signals.

## Important APIs/Data Structures
`pthread_create`, `pthread_join`, `fork`, `waitpid`, `sigprocmask`, `sigaction`, `pause`, `kill`, and recursive stack growth helpers are key.

## Control Flow
`main` blocks SIGCHLD, installs SIGUSR1, forks a child that waits then grows its stack, starts a maker thread that creates and joins 1300 short-lived threads, signals the child, waits for it, then joins the maker.

## Dependencies
Depends on pthreads, fork/wait, signal queues, and Valgrind stack-growth delivery.

## Integration Points
Targets Valgrind cleanup of exited thread resources and discarding of irrelevant thread-exit notifications while preserving SIGSEGV siginfo needed for stack growth.

## Risks
The thread count stresses system limits. Timing and signal queue limits can vary, and failures may appear as child crash or timeout-like harness behavior.

## Test/Build Signals
Expected output includes progress, `stack grew OK`, and `PASS: child OK`.
