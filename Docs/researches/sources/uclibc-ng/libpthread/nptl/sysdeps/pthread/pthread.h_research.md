# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/pthread.h

## Purpose
Provides the public pthread API declarations and constants for the NPTL/uClibc pthread implementation. It exposes thread, attribute, mutex, rwlock, condition-variable, spinlock, barrier, cancellation, cleanup, TSD, scheduling, affinity, and atfork interfaces to applications while including ABI type definitions from architecture-specific bits headers.

## Important APIs/data structures
The file includes `bits/pthreadtypes.h` for opaque public types and defines public constants such as `PTHREAD_CREATE_*`, `PTHREAD_MUTEX_*_INITIALIZER*`, `PTHREAD_RWLOCK_*`, `PTHREAD_PROCESS_*`, cancellation states/types, `PTHREAD_CANCELED`, and `PTHREAD_ONCE_INIT`. It declares the main API families: `pthread_create`, `pthread_exit`, join/detach/self/equal, attribute accessors, scheduling and affinity APIs, `pthread_once`, cancellation APIs, mutex and mutexattr APIs, rwlock and rwlockattr APIs, condvar and condattr APIs, spinlock APIs, barrier APIs, key-specific data APIs, CPU clock lookup, and `pthread_atfork`. Cleanup support uses `struct _pthread_cleanup_buffer`, `__pthread_cleanup_frame`, and unwind buffer declarations.

## Control flow
This header does not implement the runtime operations. Compile-time control comes from feature-test macros such as `__USE_UNIX98`, `__USE_XOPEN2K`, `__USE_GNU`, and cancellation macro variants. Cleanup-region macros expand into scoped frame setup and teardown, while function prototypes and initializer macros bind user code to the implementation objects selected elsewhere in NPTL.

## Dependencies
Local includes/dependencies: `features.h`, `endian.h`, `sched.h`, `time.h`, `signal.h`, `bits/pthreadtypes.h`, `bits/setjmp.h`, `bits/jmp_buf_tag.h`, `bits/wordsize.h`, and `bits/uClibc_pthread.h`. It depends on the architecture-specific `bits/pthreadtypes.h` layout and libc feature macros to expose the correct standards surface.

## Integration points
Every source file implementing pthread symbols must remain compatible with this header. Static initializers here must match the field order and sizes in `bits/pthreadtypes.h` and internal casts in `pthreadP.h`. Application ABI compatibility, C library headers, cancellation unwinding, and build-time feature selection all converge here.

## Risks
Changing prototypes, feature guards, constants, cleanup macro shape, or initializer values can break source compatibility or binary compatibility. The header also carries non-portable GNU/NP extensions; hiding or exposing them under the wrong feature macro can change application builds without touching implementation code.

## Test/build signals
Build signals are header installation and compile tests across POSIX, X/Open, GNU, and uClibc feature macro combinations. Runtime confidence comes from the pthread test suite using static initializers, cancellation cleanup, joins, attributes, mutexes, rwlocks, condvars, spinlocks, barriers, TSD, and atfork handlers.
