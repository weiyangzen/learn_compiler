# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/riscv64/pthread_once.c

## Purpose
Implements or selects the pthread-once state machine for riscv64, including cleanup when initialization is canceled.

## Important APIs/Data Structures
Exposes/implements `clear_once_control`. Important data structures are futex words embedded in pthread synchronization objects and TCB cancellation fields where needed.

## Control Flow
The once routine atomically transitions the control word from uninitialized to in-progress, waits on futex/low-level locks for competing initializers, runs the init routine once, and cleanup resets state and wakes waiters if cancellation interrupts initialization.

## Dependencies
Includes `"pthreadP.h"`, `<lowlevellock.h>`. Depends on `lowlevellock`/futex primitives and architecture atomic operations.

## Integration Points
Compiled only for the selected riscv64 sysdeps path and tied into the pthread/NPTL object list by Makefile fragments.

## Risks
The once state machine must handle cancellation and wake waiters exactly once; lost wakeups or stale state can deadlock every future caller.

## Test/Build Signals
Runtime signals should come from NPTL tests covering contention, cancellation, process-shared futexes, timed waits, robust/PI paths where applicable, and architecture assembly compilation.
