# Research: sources/musl/src/sched/sched_get_priority_max.c

## Purpose

This file returns the maximum scheduling priority for a policy through the sched_get_priority_max syscall and exposes sched_get_priority_min through the same file.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `sched_get_priority_max()`, `sched_get_priority_min()`.

Kernel-facing API names referenced in the implementation include: `SYS_sched_get_priority_max`, `SYS_sched_get_priority_min`.

## Control Flow

Control flow is intentionally shallow: validate or size cpu_set inputs when needed, invoke the corresponding syscall through musl syscall helpers, and return either the syscall result or a transformed count/allocated object. Affinity helpers also compute word counts and handle allocation/free paths for dynamic CPU sets.

## Dependencies

Included headers: `<sched.h>`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`.

Kernel ABI dependencies include: `SYS_sched_get_priority_max`, `SYS_sched_get_priority_min`.

## Integration Points

Symbols such as `sched_get_priority_max`, `sched_get_priority_min` integrate this file with the POSIX scheduling and GNU CPU affinity surface, with Linux syscalls providing the real scheduler state.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/sched/sched_get_priority_max.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: scheduler wrappers return kernel results, affinity masks round-trip, and CPU-count helpers match manually counted bitsets, including empty and large sets.
