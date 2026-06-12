# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/hppa/pt-machine.h

## Purpose
Provides HPPA stack-frame and atomic test-and-set support for LinuxThreads.

## Important APIs/Data Structures
Defines `CURRENT_STACK_FRAME`, stringification helpers, and `testandset`; includes `<bits/initspin.h>`.

## Control Flow
Architecture assembly reads the stack pointer and performs atomic lock acquisition in a way compatible with HPPA spinlock initialization.

## Dependencies
Includes `<features.h>` and `<bits/initspin.h>`, relying on HPPA ABI and assembler syntax.

## Integration Points
Used by generic internal locks and by HPPA `pspinlock.c`.

## Risks
The lack of native CAS advertisement means fallback locking depends on this test-and-set primitive. Incorrect initialized lock values would break both internal and public spinlocks.

## Test/Build Signals
HPPA builds should cover internal mutexes plus public `pthread_spin_*` APIs.
