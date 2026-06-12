# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/nios2/pt-machine.h

## Purpose
Defines Nios II LinuxThreads test-and-set and stack-frame primitives.

## Important APIs/Data Structures
Provides `testandset` and `CURRENT_STACK_FRAME`.

## Control Flow
Uses Nios II architecture-specific assembly for lock acquisition and stack pointer access.

## Dependencies
Includes `<features.h>` and relies on Nios II compiler/assembler support.

## Integration Points
Supplies raw spin behavior for the generic no-CAS path and descriptor lookup for thread identity.

## Risks
No native CAS macro is advertised in the inspected symbols, so fallback lock paths depend on correct spinlock acquisition.

## Test/Build Signals
Nios II builds should run fallback lock contention and `pthread_self` tests.
