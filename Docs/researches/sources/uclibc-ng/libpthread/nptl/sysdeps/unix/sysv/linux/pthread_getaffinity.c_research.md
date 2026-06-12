# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/pthread_getaffinity.c

## Purpose
Implements pthread CPU affinity API support in `pthread_getaffinity.c`, translating pthread descriptors or attributes into kernel affinity masks.

## Important APIs/Data Structures
Exposes/implements `__pthread_getaffinity_np`.

## Control Flow
The function resolves the pthread descriptor to a TID, calls `sched_getaffinity`, translates syscall errors to pthread return codes, and clears unused tail bytes when the kernel returns a smaller mask than the caller supplied.

## Dependencies
Includes `<errno.h>`, `<limits.h>`, `<pthreadP.h>`, `<string.h>`, `<sysdep.h>`, `<sys/param.h>`, `<sys/types.h>`. Depends on Linux syscall wrappers from `sysdep.h` and NPTL thread descriptors from `pthreadP.h`/TLS headers where present.

## Integration Points
Backs GNU pthread affinity extensions and shares cpumask discovery with pthread attributes and per-thread affinity setters/getters.

## Risks
Kernel cpumask-size discovery is global and lazy; wrong size caching or failure to reject high bits can produce silent affinity truncation. Thread exit races depend on valid TID reads.

## Test/Build Signals
Runtime signals should cover set/get affinity success, oversized masks with zero and nonzero tail bytes, invalid thread descriptors, and x86_64 vgetcpu cache reset behavior.
