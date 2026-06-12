# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/pthread_setaffinity.c

## Purpose
Implements pthread CPU affinity API support in `pthread_setaffinity.c`, translating pthread descriptors or attributes into kernel affinity masks.

## Important APIs/Data Structures
Exposes/implements `__determine_cpumask_size`, `pthread_setaffinity_np`.

## Control Flow
The code lazily discovers `__kernel_cpumask_size`, validates user masks against that size, calls `sched_setaffinity` on the target TID, and optionally resets architecture CPU caches after success.

## Dependencies
Includes `<alloca.h>`, `<errno.h>`, `<pthreadP.h>`, `<sysdep.h>`, `<sys/types.h>`. Depends on Linux syscall wrappers from `sysdep.h` and NPTL thread descriptors from `pthreadP.h`/TLS headers where present.

## Integration Points
Backs GNU pthread affinity extensions and shares cpumask discovery with pthread attributes and per-thread affinity setters/getters.

## Risks
Kernel cpumask-size discovery is global and lazy; wrong size caching or failure to reject high bits can produce silent affinity truncation. Thread exit races depend on valid TID reads.

## Test/Build Signals
Runtime signals should cover set/get affinity success, oversized masks with zero and nonzero tail bytes, invalid thread descriptors, and x86_64 vgetcpu cache reset behavior.
