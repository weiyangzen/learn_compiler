# Research: sources/uclibc-ng/libpthread/nptl/pthread_getattr_np.c

## Purpose
Implements GNU `pthread_getattr_np`, reconstructing a live thread's attributes including scheduling, detach state, guard/stack information, and CPU affinity.

## Important APIs/Data Structures
Exports `pthread_getattr_np`; fills `pthread_attr_t`/`struct pthread_attr`, reads `struct pthread` fields, uses `/proc/self/maps` for the initial thread, and calls `__pthread_getaffinity_np` with growing CPU set buffers.

## Control Flow
The function locks the target descriptor, copies cached scheduler fields and flags, adds detach state if needed, copies guard size, obtains stack block fields for ordinary threads or scans `/proc/self/maps` around `__libc_stack_end` for the initial thread, marks stackaddr present, then allocates/reallocates a CPU set until affinity fits or the kernel reports unsupported.

## Dependencies
Depends on `pthreadP.h`, low-level locks, stdio unlocked/getdelim APIs, rlimit, dynamic loader stack endpoint, and affinity internals.

## Integration Points
Bridges live thread descriptors back into public attr objects, interacting with attr destroy through dynamically allocated `cpuset`.

## Risks
Initial-thread stack inference from `/proc/self/maps` can fail or be constrained by rlimit. The returned attr owns `cpuset`, so callers must destroy it. Descriptor locking must avoid races with thread exit.

## Test/Build Signals
Tests should call on self, other live threads, detached threads, initial thread, systems without affinity support, and then `pthread_attr_destroy` to verify no leaks.
