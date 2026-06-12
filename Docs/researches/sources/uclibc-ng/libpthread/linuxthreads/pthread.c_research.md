# Research: sources/uclibc-ng/libpthread/linuxthreads/pthread.c

## Purpose
Provides LinuxThreads core initialization, public thread creation and identity APIs, scheduler wrappers, process-exit integration, cancellation/restart signal handlers, and suspend/restart primitives.

## Important APIs/Data Structures
Defines `__pthread_initial_thread`, `__pthread_manager_thread`, `__pthread_main_thread`, `manager pipe descriptors`, `stack-bound globals`, `signal numbers`, `debugger constants`, `and function pointers for old/new restart implementations. Public APIs include pthread_create`, `pthread_self`, `pthread_equal`, `scheduling calls`, `concurrency calls`, `and pthread_kill_other_threads_np`.

## Control Flow
Minimal startup initializes `THREAD_SELF` and libc's thread flag pointer. Full initialization sets initial stack bounds, CAS availability, signal handlers, stdio thread mode, and exit hooks. `__pthread_initialize_manager` allocates the manager stack, creates a pipe, clones the manager, and synchronizes debug setup. `pthread_create` sends `REQ_CREATE` and suspends until the manager replies. Restart/suspend paths use either real-time signals or old resume-count emulation.

## Dependencies
Depends on `internals.h`, `spinlock.h`, `restart.h`, `debug.h`, `architecture pt-machine.h macros`, `libc signal/syscall wrappers`, `clone/__clone2`, `and __libc_pthread_init`.

## Integration Points
Central entry point for `manager.c`, `join.c`, synchronization waits, signal handling, fork reset, libc stdio, xlocale, and debugger events.

## Risks
This file owns process-global state and signal numbers. Regressions can break every blocking primitive. Special cases for TLS, NOMMU, realtime signals, static linking, and manager identity require architecture coverage.

## Test/Build Signals
Run basic create/join, cancellation, signal restart, timed waits, process exit, `exec` cleanup, scheduler get/set, static linking, TLS/non-TLS, MMU/NOMMU, and real-time-signal/no-real-time-signal configurations.
