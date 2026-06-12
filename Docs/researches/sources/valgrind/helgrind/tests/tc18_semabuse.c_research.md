# Research: sources/valgrind/helgrind/tests/tc18_semabuse.c

## Purpose
This negative test deliberately abuses semaphore APIs to ensure Helgrind intercepts them, reports appropriate errors, and does not crash.

## Important APIs/Data Structures
Local `sem_t s1` is initialized with a huge count, reinitialized normally, overwritten with `0x55`, waited on, posted through `safe-semaphore.h`, and destroyed. A watchdog thread exits after 10 seconds if the test hangs.

## Control Flow
`main()` starts the watchdog, performs invalid and valid semaphore operations, and exits. The watchdog sleeps then prints a timeout message and exits the process if needed.

## Dependencies
It depends on pthreads, semaphores, `safe-semaphore.h`, string memory filling, and platform macros such as `VGO_solaris`.

## Integration Points
`Makefile.am` builds it by default except notes Darwin unsupported behavior. It validates semaphore wrappers and invalid-object resilience.

## Risks
Invalid semaphore behavior is highly libc-dependent; the safe wrapper prevents some aborts but cannot make every platform identical. The watchdog can mask a hang as a clean process exit if expected files are not strict.

## Test/Build Signals
Expected stderr includes controlled semaphore misuse diagnostics and no watchdog timeout.
