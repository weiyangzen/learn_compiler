# Research: sources/valgrind/gdbserver_tests/sleepers.c

## Purpose
Multithreaded sleep/burn workload for gdbserver tests that need controllable live threads, blocking syscalls, CPU activity, and signal handling.

## Important APIs/Data Structures
Global controls include `loops`, `sleepms`, `burn`, `thread_ready`, `report_finished`, and `nr_sleeper_or_burner`. `struct spec` describes each worker's name, sleep/burn flags, and timeout slot. Uses pthread condition/mutex readiness synchronization, `select` for sleeps, optional Linux `sched_setaffinity`, and `whoami` for debugger-invoked reporting.

## Control Flow
`main` parses loop/sleep/burn/thread-spec/affinity arguments, installs SIGUSR handlers, optionally sets CPU affinity, creates up to three worker threads based on the spec, waits after each creation until the worker reports ready, runs the same sleeper/burner loop in main, joins created workers, and exits.

## Dependencies
Depends on pthreads, POSIX signals, `select`, optional Linux `sched_setaffinity`, and syscall `gettid` where available.

## Integration Points
Used by gdbserver tests that interrupt, inspect, or call functions in active multithreaded inferiors. The makefile links it with `-lpthread`.

## Risks
Timing-sensitive by nature. CPU affinity is Linux-only and best-effort. Finish messages may be nondeterministic if `report_finished` is changed. Shared globals intentionally expose state to debugger tests.

## Test/Build Signals
Expected stderr includes configuration and thread readiness/finish messages, with stable behavior under configured sleep/burn parameters.
