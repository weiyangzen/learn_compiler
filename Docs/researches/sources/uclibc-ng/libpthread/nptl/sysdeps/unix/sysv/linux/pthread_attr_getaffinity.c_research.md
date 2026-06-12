# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/pthread_attr_getaffinity.c

## Purpose
- Implements `pthread_attr_getaffinity_np` for retrieving the CPU affinity mask stored in pthread attributes.

## Important APIs/Data Structures
- Defines the pthread attribute affinity getter, operating on `pthread_attr_t`/internal `struct pthread_attr` and `cpu_set_t` buffers.

## Control Flow
- Validates/copies the stored cpuset into the caller buffer and reports errors when the requested size cannot represent the stored affinity data.

## Dependencies
- Depends on pthread private attribute layout, sched CPU-set definitions, string/memory copying, and errno values.

## Integration Points
- Complements pthread attribute affinity setters and feeds pthread_create scheduling/affinity decisions.

## Risks
- Size handling must avoid truncating affinity masks silently; internal/public attribute layout casts must match ABI headers.

## Test/Build Signals
- Signals include attr set/get affinity round trips, small-buffer errors, NULL/default affinity behavior, and CPU-set size variation tests.
