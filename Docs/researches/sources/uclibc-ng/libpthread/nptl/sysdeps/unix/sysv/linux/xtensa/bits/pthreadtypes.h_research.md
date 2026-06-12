# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/xtensa/bits/pthreadtypes.h

## Purpose
Defines the public pthread opaque type layouts and size constants for the xtensa Linux NPTL ABI.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol. Key macros/constants include `_BITS_PTHREADTYPES_H`, `__SIZEOF_PTHREAD_ATTR_T`, `__SIZEOF_PTHREAD_MUTEX_T`, `__SIZEOF_PTHREAD_MUTEXATTR_T`, `__SIZEOF_PTHREAD_COND_T`, `__SIZEOF_PTHREAD_COND_COMPAT_T`, `__SIZEOF_PTHREAD_CONDATTR_T`, `__SIZEOF_PTHREAD_RWLOCK_T`, `__SIZEOF_PTHREAD_RWLOCKATTR_T`, `__SIZEOF_PTHREAD_BARRIER_T`, `__SIZEOF_PTHREAD_BARRIERATTR_T`, `__have_pthread_attr_t`. Important data structures are opaque unions for `pthread_attr_t`, `pthread_mutex_t`, `pthread_cond_t`, `pthread_rwlock_t`, `pthread_barrier_t`, and related attribute types.

## Control Flow
The preprocessor exposes constants, typedefs, and unions; consumers include this header and compile against fixed sizes rather than executing runtime logic.

## Dependencies
Includes `<endian.h>`. Defines or overrides `_BITS_PTHREADTYPES_H`, `__SIZEOF_PTHREAD_ATTR_T`, `__SIZEOF_PTHREAD_MUTEX_T`, `__SIZEOF_PTHREAD_MUTEXATTR_T`, `__SIZEOF_PTHREAD_COND_T`, `__SIZEOF_PTHREAD_COND_COMPAT_T`, `__SIZEOF_PTHREAD_CONDATTR_T`, `__SIZEOF_PTHREAD_RWLOCK_T`, `__SIZEOF_PTHREAD_RWLOCKATTR_T`, `__SIZEOF_PTHREAD_BARRIER_T`.

## Integration Points
Installed or included as an architecture-specific public bits header consumed by pthread/semaphore clients and libc internals.

## Risks
Public ABI constants must not drift: changing sizes, alignment, or field ordering can break existing binaries and cross-architecture compatibility.

## Test/Build Signals
Build signals are header self-consistency, ABI size checks, and successful compilation of pthread/semaphore users for the target architecture.
