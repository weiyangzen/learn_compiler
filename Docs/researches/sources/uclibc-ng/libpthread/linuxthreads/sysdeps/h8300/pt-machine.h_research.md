# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/h8300/pt-machine.h

## Purpose
Defines H8/300-specific test-and-set and stack-frame support for LinuxThreads.

## Important APIs/Data Structures
Provides `testandset` and `CURRENT_STACK_FRAME`.

## Control Flow
Architecture assembly handles atomic setting of spinlock words and stack pointer capture.

## Dependencies
Includes `<features.h>` and relies on H8/300 compiler assembly constraints.

## Integration Points
Feeds the non-CAS fastlock fallback in `spinlock.c` and descriptor lookup in `pthread.c`.

## Risks
Without native CAS advertised, lock correctness depends on `testandset` and the fallback spinlock path.

## Test/Build Signals
Build H8/300 and run spinlock, mutex, and thread creation tests under optimization.
