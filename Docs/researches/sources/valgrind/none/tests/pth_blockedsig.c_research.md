# Research: sources/valgrind/none/tests/pth_blockedsig.c

## Purpose
This test ensures a signal blocked in the main thread remains blocked when another thread targets that main thread with `pthread_kill`.

## Important APIs/data structures
`main_thread` stores `pthread_self()` for the main thread. A `sigset_t newmask` blocks `SIGUSR1`, and `sigaction` installs `sig_usr1`, which prints a failure diagnostic if reached.

## Control flow
`main()` blocks `SIGUSR1`, installs the handler, records its thread id, creates `child_main`, and joins it. The child sleeps one second, prints that it is sending `SIGUSR1`, and calls `pthread_kill(main_thread, SIGUSR1)`.

## Dependencies
The source uses POSIX threads, thread-directed signal delivery, signal masks, `sleep`, and standard diagnostics.

## Integration points
It exercises Valgrind's per-thread signal-mask model and `pthread_kill` routing. The important distinction is targeted delivery to a thread whose mask blocks the signal.

## Risks
If the signal is mishandled, the failure appears as handler output rather than a nonzero exit. Harness expected-output matching is therefore important.

## Test/build signals
Expected output includes the child send message and no `SHOULD NOT BE HERE` line. Normal exit `0` without handler output indicates correct blocked-signal behavior.
