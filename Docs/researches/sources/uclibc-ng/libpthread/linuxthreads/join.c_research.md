# Research: sources/uclibc-ng/libpthread/linuxthreads/join.c

## Purpose
Implements thread termination and joining for LinuxThreads: `pthread_exit`, `pthread_join`, `GNU nonportable join variants`, `and pthread_detach`.

## Important APIs/Data Structures
The file operates on `pthread_descr`, `pthread_handle`, `struct pthread_request`, `and pthread_extricate_if. Public APIs are pthread_exit`, `pthread_join`, `pthread_tryjoin_np`, `pthread_timedjoin_np`, `and pthread_detach; the internal exit path is __pthread_do_exit`.

## Control Flow
`pthread_exit` delegates to `__pthread_do_exit`, which disables cancellation, runs cleanup handlers, destroys thread-specific data, stores `p_retval`, marks `p_terminated`, restarts a joiner, and exits the clone task. Join calls validate the handle, reject self-join, detached, or already-joined targets, optionally set `p_joining`, suspend, handle cancellation, return the target retval, and send `REQ_FREE` to the manager. Timed join removes itself from `p_joining` on timeout.

## Dependencies
Depends on `internals.h descriptor fields`, `spinlock.h fast locks and extrication setup`, `restart.h suspend/restart wrappers`, `debug.h`, and the manager request pipe.

## Integration Points
The manager reclaims resources after `REQ_FREE`. Cancellation code can invoke `join_extricate_func` to clear a pending join. Thread debugging events are reported through `__linuxthreads_death_event`.

## Risks
Correctness depends on holding handle locks around descriptor state, especially `p_joining`, `p_terminated`, `and p_detached`. Timeout and cancellation races are resolved cooperatively; changing wakeup logic can leak unreaped threads or strand joiners.

## Test/Build Signals
Exercise join success, self-join `EDEADLK`, detached/already-joined `EINVAL`, invalid `ESRCH`, tryjoin `EBUSY`, timedjoin `ETIMEDOUT`, cancellation during join, and main-thread `pthread_exit` waiting for live threads.
