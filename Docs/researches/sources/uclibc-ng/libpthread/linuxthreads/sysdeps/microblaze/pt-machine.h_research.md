# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/microblaze/pt-machine.h

## Purpose
Provides MicroBlaze LinuxThreads stack-frame and CAS primitives with release semantics.

## Important APIs/Data Structures
Defines `CURRENT_STACK_FRAME`, `HAS_COMPARE_AND_SWAP`, `HAS_COMPARE_AND_SWAP_WITH_RELEASE_SEMANTICS`, `MEMORY_BARRIER`, `__compare_and_swap`, release CAS, and `testandset`.

## Control Flow
CAS loops over MicroBlaze atomic instructions or inline assembly, with release CAS adding a memory barrier before the atomic update.

## Dependencies
Includes `<features.h>` and relies on MicroBlaze assembler/register conventions.

## Integration Points
`spinlock.h` uses release-semantic CAS for lock release and normal CAS for acquisition. `pthread.c` uses stack-frame macros.

## Risks
The barrier macro is compiler-only, so hardware ordering assumptions must be valid for supported MicroBlaze systems. CAS failure/success return convention must match generic code.

## Test/Build Signals
MicroBlaze lock stress tests should include unlock handoff, timedlock timeout, and optimization-sensitive builds.
