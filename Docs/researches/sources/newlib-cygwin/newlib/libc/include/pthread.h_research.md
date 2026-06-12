# Research: sources/newlib-cygwin/newlib/libc/include/pthread.h

## Purpose
This header declares POSIX thread APIs and related optional synchronization families for Newlib targets that advertise thread support.

## Important APIs/data structures
It defines cleanup support via `struct _pthread_cleanup_context`, initializer macros `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_COND_INITIALIZER`, `PTHREAD_ONCE_INIT`, `PTHREAD_BARRIER_SERIAL_THREAD`, and `PTHREAD_RWLOCK_INITIALIZER`, plus cancellation constants. It declares mutex, condition variable, attribute, scheduling, key, cancellation, barrier, spinlock, and read/write lock functions.

## Control flow
Most declarations are gated by `_POSIX_THREADS`; optional groups are further gated by `_UNIX98_THREAD_MUTEX_ATTRIBUTES`, `_POSIX_TIMEOUTS`, `_POSIX_THREAD_PRIORITY_SCHEDULING`, `_POSIX_THREAD_PRIO_INHERIT`, `_POSIX_THREAD_PRIO_PROTECT`, `_POSIX_BARRIERS`, `_POSIX_SPIN_LOCKS`, `_POSIX_READER_WRITER_LOCKS`, GNU visibility, and POSIX Issue 8 visibility.

## Dependencies
It includes `<unistd.h>`, and under thread support includes `<sys/types.h>`, `<time.h>`, `<sched.h>`, and `<sys/cdefs.h>`.

## Integration points
The concrete pthread object types come from system type headers, especially `sys/_pthreadtypes.h`. Scheduler APIs integrate with `sched.h`; timeout APIs depend on `struct timespec` and `clockid_t`.

## Risks
Feature macros must match the target's actual pthread implementation. Static initializer macros must match object representations, and cleanup push/pop macros intentionally open and close lexical scopes, so small syntax changes can break user code.

## Test/build signals
Build tests should compile representative code for each advertised POSIX option. Runtime tests should cover mutexes, condition timeouts, thread-specific data, cancellation cleanup, joins, barriers, spinlocks, and rwlocks where enabled.
