# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/nds32/bits/pthreadtypes.h

## Purpose
- Public ABI layout header for POSIX thread opaque types on nds32; it fixes the sizes and internal field layout behind `pthread_*` typedefs.

## Important APIs/Data Structures
- Defines/typedefs `pthread_t`, `pthread_attr_t`, mutex/cond/rwlock/barrier opaque unions, `pthread_key_t`, `pthread_once_t`, and `pthread_spinlock_t`.
- Important size macros include `__SIZEOF_PTHREAD_ATTR_T=36`, `__SIZEOF_PTHREAD_MUTEX_T=24`, `__SIZEOF_PTHREAD_MUTEXATTR_T=4`, `__SIZEOF_PTHREAD_COND_T=48`, `__SIZEOF_PTHREAD_COND_COMPAT_T=12`, `__SIZEOF_PTHREAD_CONDATTR_T=4`, among others.

## Control Flow
- Header-only ABI data: consumers allocate opaque unions sized by macros while libpthread interprets the embedded `__data` fields.

## Dependencies
- May include endian/word-size architecture headers; otherwise depends on C ABI alignment and kernel futex semantics used by mutex-like fields.

## Integration Points
- Included by pthread public headers and by low-level synchronization internals; any change must match initializers and assembly/C implementations for the same architecture.

## Risks
- High ABI risk: size, alignment, endianness, or field-order changes break binary compatibility for applications and shared libraries.

## Test/Build Signals
- Build/test signals include compiling pthread headers for the architecture, ABI size checks, mutex/cond/rwlock/barrier runtime tests, and static initializer compatibility.
