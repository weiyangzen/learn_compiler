# Research: sources/valgrind/none/tests/timer_delete.c

## Purpose
Stress-tests a race where a rapidly firing POSIX timer is deleted before the SIGALRM handler is changed to a fail-fast default surrogate.

## Important APIs/Data Structures
`timer_create`, `timer_settime`, `timer_delete`, `sigaction`, `sigevent`, `itimerspec`, `CLOCK_REALTIME`, and `SIGEV_SIGNAL` are central.

## Control Flow
`main` runs 10000 iterations. Each iteration installs a SIGALRM handler, creates and arms a 20 microsecond interval timer, deletes it, then installs a handler that fails if any late SIGALRM is delivered.

## Dependencies
Depends on POSIX timers and signal delivery.

## Integration Points
Targets Valgrind timer lifecycle and signal cancellation behavior around `timer_delete`.

## Risks
The test is intentionally race-sensitive; heavily loaded systems may expose true kernel-level timing differences. It exits immediately on any unexpected late signal.

## Test/Build Signals
No output and exit 0 indicate no deleted timer delivered a late SIGALRM.
