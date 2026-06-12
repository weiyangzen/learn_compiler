# Research: sources/valgrind/none/tests/pselect_alarm.c

## Purpose
This is the `pselect` counterpart to the bug 359871 signal-mask regression test. It ensures a client-supplied `pselect` mask cannot block Valgrind's internal termination handling and that invalid masks are reported correctly on Linux.

## Important APIs/data structures
The shared readiness variables are `ready`, `mutex`, and `cond`. `mythr()` builds a full `sigset_t` and repeatedly calls `pselect(0, NULL, NULL, NULL, &ts, &ss)`.

## Control flow
The main thread starts the worker and waits for readiness. On Linux it additionally asserts that `pselect` with a bogus sigmask pointer returns `-1` and sets `errno` to `EFAULT`. It then arms `alarm(1)` and sleeps forever.

## Dependencies
The source uses POSIX `pselect`, pthread synchronization, signal sets, `alarm`, `sleep`, and `assert`. The bad-pointer check is conditional on `VGO_linux`.

## Integration points
It targets Valgrind's syscall wrapping for `pselect`, especially copying and sanitizing sigmask arguments and preserving guest-visible `errno`.

## Risks
The expected end state is signal termination, so the harness must not classify the alarm as an unexpected crash. The bad pointer assertion is Linux-specific and would be unsafe to assume elsewhere.

## Test/build signals
Success means the Linux assertions pass and the process is killed by unhandled `SIGALRM`. A hang indicates mask handling let termination stay blocked; an assertion failure points to bad `errno` or pointer handling.
