# Research: sources/musl/include/pthread.h

## Purpose
Declares POSIX threading types, synchronization primitives, attributes, cancellation, thread-specific data, and GNU/BSD extensions. The file has 244 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `__ptcb`. Function declarations include `pthread_create`, `pthread_detach`, `pthread_exit`, `pthread_join`, `pthread_self`, `pthread_equal`, `pthread_setcancelstate`, `pthread_setcanceltype`, `pthread_testcancel`, `pthread_cancel`, `pthread_getschedparam`, `pthread_setschedparam`, `pthread_setschedprio`, `pthread_once`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `pthread_mutex_trylock`, plus 93 more. Representative object-like macros/constants include `PTHREAD_CREATE_JOINABLE`, `PTHREAD_CREATE_DETACHED`, `PTHREAD_MUTEX_NORMAL`, `PTHREAD_MUTEX_DEFAULT`, `PTHREAD_MUTEX_RECURSIVE`, `PTHREAD_MUTEX_ERRORCHECK`, `PTHREAD_MUTEX_STALLED`, `PTHREAD_MUTEX_ROBUST`, `PTHREAD_PRIO_NONE`, `PTHREAD_PRIO_INHERIT`, `PTHREAD_PRIO_PROTECT`, `PTHREAD_INHERIT_SCHED`, `PTHREAD_EXPLICIT_SCHED`, `PTHREAD_SCOPE_SYSTEM`, `PTHREAD_SCOPE_PROCESS`, `PTHREAD_PROCESS_PRIVATE`, `PTHREAD_PROCESS_SHARED`, `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_RWLOCK_INITIALIZER`, `PTHREAD_COND_INITIALIZER`, plus 6 more. Function-like macros include `PTHREAD_CANCELED`, `PTHREAD_BARRIER_SERIAL_THREAD`, `PTHREAD_NULL`, `pthread_equal`, `pthread_cleanup_push`, `pthread_cleanup_pop`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`, `sched.h`, `time.h`. `bits/alltypes.h` type requests: `time_t`, `clockid_t`, `struct_timespec`, `sigset_t`, `pthread_t`, `pthread_attr_t`, `pthread_mutexattr_t`, `pthread_condattr_t`, `pthread_rwlockattr_t`, `pthread_barrierattr_t`, `pthread_mutex_t`, `pthread_cond_t`, `pthread_rwlock_t`, `pthread_barrier_t`, plus 4 more. Conditional surfaces depend on `_GNU_SOURCE`, `__cplusplus`.

## Integration Points
Integrates `bits/alltypes.h`, scheduler/time/signal types, libc thread startup, synchronization objects, and cancellation/runtime support.

## Risks
Public initializer bit patterns and opaque object sizes come from `bits/alltypes.h`; mismatches can corrupt synchronization objects shared across translation units or processes.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/pthread.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
