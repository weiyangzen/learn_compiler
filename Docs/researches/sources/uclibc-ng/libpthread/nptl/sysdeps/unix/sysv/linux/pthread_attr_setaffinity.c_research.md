# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/pthread_attr_setaffinity.c

## Purpose
Implements pthread CPU affinity API support in `pthread_attr_setaffinity.c`, translating pthread descriptors or attributes into kernel affinity masks.

## Important APIs/Data Structures
Exposes/implements `pthread_attr_setaffinity_np`.

## Control Flow
The function validates or clears the attribute cpuset. For non-null masks it lazily determines kernel cpumask size, rejects nonzero bytes beyond the kernel-supported size, reallocates attribute storage if needed, then copies the user mask.

## Dependencies
Includes `<assert.h>`, `<errno.h>`, `<limits.h>`, `<stdlib.h>`, `<string.h>`, `<pthreadP.h>`. Depends on Linux syscall wrappers from `sysdep.h` and NPTL thread descriptors from `pthreadP.h`/TLS headers where present.

## Integration Points
Backs GNU pthread affinity extensions and shares cpumask discovery with pthread attributes and per-thread affinity setters/getters.

## Risks
Kernel cpumask-size discovery is global and lazy; wrong size caching or failure to reject high bits can produce silent affinity truncation. Thread exit races depend on valid TID reads.

## Test/Build Signals
Runtime signals should cover set/get affinity success, oversized masks with zero and nonzero tail bytes, invalid thread descriptors, and x86_64 vgetcpu cache reset behavior.
