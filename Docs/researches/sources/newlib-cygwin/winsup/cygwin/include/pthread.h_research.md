# Research: sources/newlib-cygwin/winsup/cygwin/include/pthread.h

## Purpose
Declares pthread constants, initialization macros, cleanup handlers, attribute APIs, synchronization APIs, thread-local storage APIs, cancellation APIs, and scheduling hooks.

## Important APIs/Data Structures
Important declarations include functions `pthread_attr_destroy`, `pthread_attr_getdetachstate`, `pthread_attr_getguardsize`, `pthread_attr_getinheritsched`, `pthread_attr_getschedparam`, `pthread_attr_getschedpolicy`, `pthread_attr_getscope`, `pthread_attr_init`, `pthread_attr_setdetachstate`, `pthread_attr_setguardsize`, `pthread_attr_setinheritsched`, `pthread_attr_setschedparam`, `pthread_attr_setschedpolicy`, `pthread_attr_setscope`, `pthread_attr_getstack`, `pthread_attr_setstack`, and 95 more; structs `_pthread_cleanup_handler`; typedefs `__pthread_cleanup_handler`; and macros/constants `PTHREAD_CANCEL_ASYNCHRONOUS`, `PTHREAD_CANCEL_ENABLE`, `PTHREAD_CANCEL_DEFERRED`, `PTHREAD_CANCEL_DISABLE`, `PTHREAD_CANCELED`, `PTHREAD_CREATE_DETACHED`, `PTHREAD_CREATE_JOINABLE`, `PTHREAD_EXPLICIT_SCHED`, `PTHREAD_INHERIT_SCHED`, `PTHREAD_MUTEX_RECURSIVE`, `PTHREAD_MUTEX_ERRORCHECK`, `PTHREAD_MUTEX_NORMAL`, `PTHREAD_MUTEX_DEFAULT`, `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_ONCE_INIT`, `PTHREAD_PRIO_NONE`, `PTHREAD_PRIO_INHERIT`, `PTHREAD_PRIO_PROTECT`, and 12 more. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_PTHREAD_H` guard; then imports `sys/types.h`, `signal.h`, `sched.h`, `time.h` before exposing local declarations; conditional blocks gate declarations on `_PTHREAD_H`, `__cplusplus`, `defined(_POSIX_THREAD_PRIO_INHERIT) && _POSIX_THREAD_PRIO_INHERIT >= 0`, `!defined(__INSIDE_CYGWIN__) || !defined(__cplusplus)`, `__POSIX_VISIBLE >= 200112`, and 7 more; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/types.h`, `signal.h`, `sched.h`, `time.h`.

## Integration Points
Integrates pthread-compatible objects with POSIX threads, C11 threads, cancellation, synchronization, and thread-local storage consumers.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; initializer and opaque-object size mismatches can corrupt synchronization state.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
