# Research: sources/musl/src/sched/sched_getcpu.c

## Purpose

This file returns the current CPU number using the getcpu syscall when available and falls back to parsing /proc/self/stat for older kernels.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `getcpu_init()`, `sched_getcpu()`.

Important macros/constants in this file include: `_GNU_SOURCE`.

Kernel-facing API names referenced in the implementation include: `SYS_getcpu`.

## Control Flow

Control flow is intentionally shallow: validate or size cpu_set inputs when needed, invoke the corresponding syscall through musl syscall helpers, and return either the syscall result or a transformed count/allocated object. Affinity helpers also compute word counts and handle allocation/free paths for dynamic CPU sets.

## Dependencies

Included headers: `<errno.h>`, `<sched.h>`, `"syscall.h"`, `"atomic.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall`.

Kernel ABI dependencies include: `SYS_getcpu`.

Behavior depends on conditional compilation paths, errno/error propagation.

## Integration Points

Symbols such as `getcpu_init`, `sched_getcpu` integrate this file with the POSIX scheduling and GNU CPU affinity surface, with Linux syscalls providing the real scheduler state.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/sched/sched_getcpu.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: scheduler wrappers return kernel results, affinity masks round-trip, and CPU-count helpers match manually counted bitsets, including empty and large sets.
