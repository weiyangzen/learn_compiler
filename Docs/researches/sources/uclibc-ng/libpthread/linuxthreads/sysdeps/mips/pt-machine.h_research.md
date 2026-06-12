# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/mips/pt-machine.h

## Purpose
Provides MIPS LinuxThreads stack and atomic primitives.

## Important APIs/Data Structures
Defines `testandset`, `CURRENT_STACK_FRAME`, `HAS_COMPARE_AND_SWAP`, and `__compare_and_swap`.

## Control Flow
Uses MIPS load-linked/store-conditional style assembly for atomic operations and reads the stack pointer for current-thread lookup.

## Dependencies
Includes `<features.h>` and depends on MIPS ISA/ABI details.

## Integration Points
Enables native CAS fastlocks and stack-based descriptor lookup.

## Risks
MIPS LL/SC constraints are sensitive to memory clobbers and branch delay/assembler details. Incorrect barriers can cause intermittent lock failures.

## Test/Build Signals
Run MIPS high-contention mutex/semaphore/rwlock tests and verify `pthread_self` under default and user stacks.
