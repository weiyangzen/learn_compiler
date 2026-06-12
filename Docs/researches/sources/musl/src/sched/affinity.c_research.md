# Research: sources/musl/src/sched/affinity.c

## Purpose

Implements CPU affinity helpers and GNU cpu_set allocation/counting routines around the Linux sched_getaffinity and sched_setaffinity syscalls.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `sched_setaffinity()`, `pthread_setaffinity_np()`, `do_getaffinity()`, `sched_getaffinity()`, `pthread_getaffinity_np()`.

Important macros/constants in this file include: `_GNU_SOURCE`.

Kernel-facing API names referenced in the implementation include: `SYS_sched_setaffinity`, `SYS_sched_getaffinity`.

## Control Flow

Control flow is intentionally shallow: validate or size cpu_set inputs when needed, invoke the corresponding syscall through musl syscall helpers, and return either the syscall result or a transformed count/allocated object. Affinity helpers also compute word counts and handle allocation/free paths for dynamic CPU sets.

## Dependencies

Included headers: `<sched.h>`, `<string.h>`, `"pthread_impl.h"`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall`, `memset`.

Kernel ABI dependencies include: `SYS_sched_setaffinity`, `SYS_sched_getaffinity`.

## Integration Points

Symbols such as `sched_setaffinity`, `pthread_setaffinity_np`, `do_getaffinity`, `sched_getaffinity`, `pthread_getaffinity_np` integrate this file with the POSIX scheduling and GNU CPU affinity surface, with Linux syscalls providing the real scheduler state.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/sched/affinity.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: scheduler wrappers return kernel results, affinity masks round-trip, and CPU-count helpers match manually counted bitsets, including empty and large sets.
