# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/timer_create.c

## Purpose
Implements or declares the user-space POSIX timer emulation used by librt/NPTL, including timer descriptors, helper threads, queues, and timer lifecycle calls.

## Important APIs/data structures
Functions present: `timer_create. Visible types/structures: sigevent`, `timer_node`, `thread_node. Timer state centers on struct timer_node`, `struct thread_node`, `__timer_array`, `__timer_mutex`, free/active lists, and helper-thread condition variables.

## Control flow
Create initializes the module once, validates the sigevent, allocates a timer node, finds or starts a helper thread, queues state under `__timer_mutex`, and returns an opaque timer id.

## Dependencies
Local includes/dependencies: `errno.h`, `signal.h`, `pthread.h`, `time.h`, `unistd.h`, `posix-timer.h. It depends on pthread mutex/condition APIs`, `time/signal headers`, `posix-timer.h`, and librt build integration.

## Integration points
Integrated with librt `timer_*` symbols, helper threads created through pthreads, signal delivery, atfork reset, and makefile object lists.

## Risks
Timer queues are global and helper-thread driven; races around deletion, fork, expiry recomputation, or signal delivery can produce leaks, missed notifications, or stale timer ids.

## Test/build signals
Build signal is librt/NPTL object inclusion; runtime tests should cover create/set/get/delete, one-shot and periodic timers, SIGEV_SIGNAL, SIGEV_THREAD, overruns, and fork reinitialization.
