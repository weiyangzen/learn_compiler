# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/cris/pt-machine.h

## Purpose
Supplies CRIS-specific LinuxThreads test-and-set and stack-frame primitives.

## Important APIs/Data Structures
Defines `testandset` and `CURRENT_STACK_FRAME`.

## Control Flow
Inline assembly performs atomic lock acquisition and stack-pointer extraction.

## Dependencies
Includes `<features.h>` and depends on CRIS assembler support.

## Integration Points
Used by raw spinlocks and stack-based `thread_self` discovery.

## Risks
Lack of advertised CAS means code may use emulated compare-and-swap paths, so `testandset` correctness is especially important.

## Test/Build Signals
CRIS builds should run spinlock fallback tests, pthread create/self tests, and semaphore/rwlock wait queues.
