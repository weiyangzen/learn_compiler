# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/bfin/pt-machine.h

## Purpose
Defines Blackfin-specific atomic primitives for LinuxThreads.

## Important APIs/Data Structures
Implements `testandset`, declares/implements `__compare_and_swap`, and defines `HAS_COMPARE_AND_SWAP`. Comments note kernel trap use for atomic test-and-set.

## Control Flow
Atomic operations route through Blackfin-specific assembly/trap mechanisms to provide inter-thread synchronization.

## Dependencies
Includes `<features.h>` and depends on Blackfin kernel support for the atomic trap.

## Integration Points
Used by `spinlock.h` and `spinlock.c` to choose native CAS rather than emulated CAS.

## Risks
Kernel trap ABI or CPU support differences can break atomicity. The file is synchronization-critical even though it is small.

## Test/Build Signals
Run Blackfin builds with mutex, rwlock, semaphore, and timedlock contention to verify native CAS paths.
