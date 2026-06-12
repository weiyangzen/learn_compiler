# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/_pthreadtypes.h

## Purpose
Defines the low-level pthread object typedefs shared by pthread and C11-thread headers.

## Important APIs/Data Structures
Important declarations include functions none declared; structs `__pthread_t`, `__pthread_mutex_t`, `__pthread_key_t`, `__pthread_attr_t`, `__pthread_mutexattr_t`, `__pthread_condattr_t`, `__pthread_cond_t`, `__pthread_barrierattr_t`, `__pthread_barrier_t`, `__pthread_spinlock_t`, `__pthread_rwlock_t`, `__pthread_rwlockattr_t`; typedefs `pthread_once_t`, `pthread_t`, `pthread_mutex_t`, `pthread_key_t`, `pthread_attr_t`, `pthread_mutexattr_t`, `pthread_condattr_t`, `pthread_cond_t`, `pthread_barrier_t`, `pthread_barrierattr_t`, `pthread_spinlock_t`, `pthread_rwlock_t`, `pthread_rwlockattr_t`, `sem_t`; and macros/constants none declared. The header role is public C/POSIX compatibility include, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_SYS__PTHREADTYPES_H_` guard; then imports `sys/cpuset.h` before exposing local declarations; conditional blocks gate declarations on `_SYS__PTHREADTYPES_H_`, `!defined(__INSIDE_CYGWIN__) || !defined(__cplusplus)`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `sys/cpuset.h`; machine-level Newlib typedef and lock/cpuset support.

## Integration Points
Integrates pthread-compatible objects with POSIX threads, C11 threads, cancellation, synchronization, and thread-local storage consumers.

## Risks
structure and typedef changes can break ABI or binary compatibility; feature-test or architecture guards can expose different APIs across builds; initializer and opaque-object size mismatches can corrupt synchronization state.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures.
