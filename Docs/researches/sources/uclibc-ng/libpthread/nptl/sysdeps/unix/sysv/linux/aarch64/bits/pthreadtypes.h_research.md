# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/aarch64/bits/pthreadtypes.h

## Purpose
Defines public pthread/semaphore API surface or ABI-visible opaque type layouts that applications and libc internals must agree on.

## Important APIs/data structures
Key macros/constants: `_BITS_PTHREADTYPES_H`, `__SIZEOF_PTHREAD_ATTR_T`, `__SIZEOF_PTHREAD_MUTEX_T`, `__SIZEOF_PTHREAD_MUTEXATTR_T`, `__SIZEOF_PTHREAD_COND_T`, `__SIZEOF_PTHREAD_COND_COMPAT_T`, `__SIZEOF_PTHREAD_CONDATTR_T`, `__SIZEOF_PTHREAD_RWLOCK_T`, `__SIZEOF_PTHREAD_RWLOCKATTR_T`, `__SIZEOF_PTHREAD_BARRIER_T`, `__SIZEOF_PTHREAD_BARRIERATTR_T`, `__PTHREAD_RWLOCK_INT_FLAGS_SHARED. Visible types/structures: unsigned`, `pthread_attr_t`, `__pthread_internal_list`, `int`, `volatile`, `__pthread_mutex_s`.

## Control flow
The file is mostly declarations: consumers include it, the compiler enforces prototypes and opaque object sizes, and static initializers rely on exact field positions.

## Dependencies
Local includes/dependencies: `endian.h`.

## Integration points
Included by public headers and ABI consumers; changes affect application binary compatibility and every implementation file casting opaque objects to internal forms.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signals are header installation and ABI compile tests; runtime confidence comes from the pthread test suite using static initializers and opaque object sizes.
