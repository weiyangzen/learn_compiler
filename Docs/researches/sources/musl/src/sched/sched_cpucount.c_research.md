# Research: sources/musl/src/sched/sched_cpucount.c

## Purpose

Counts the number of set CPUs in a caller-supplied cpu_set_t-sized bitmap.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `__sched_cpucount()`.

Important macros/constants in this file include: `_GNU_SOURCE`.

## Control Flow

Control flow is intentionally shallow: validate or size cpu_set inputs when needed, invoke the corresponding syscall through musl syscall helpers, and return either the syscall result or a transformed count/allocated object. Affinity helpers also compute word counts and handle allocation/free paths for dynamic CPU sets.

## Dependencies

Included headers: `<sched.h>`.

## Integration Points

Symbols such as `__sched_cpucount` integrate this file with the POSIX scheduling and GNU CPU affinity surface, with Linux syscalls providing the real scheduler state.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/sched/sched_cpucount.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: scheduler wrappers return kernel results, affinity masks round-trip, and CPU-count helpers match manually counted bitsets, including empty and large sets.
