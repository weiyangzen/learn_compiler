# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/x86_64/pthread_rwlock_timedrdlock.S

## Purpose
Implements the x86_64 assembly fast path for pthread read/write lock operation `pthread_rwlock_timedrdlock.S`.

## Important APIs/Data Structures
Exposes/implements `pthread_rwlock_timedrdlock`. Key macros/constants include `VSYSCALL_ADDR_vgettimeofday`, `VALREG`. Important data structures are futex words embedded in pthread synchronization objects and TCB cancellation fields where needed.

## Control Flow
The assembly routine updates rwlock counters with atomic instructions, uses futex waits for contention or timeout, and wakes readers/writers according to the rwlock state machine.

## Dependencies
Includes `<sysdep.h>`, `<lowlevellock.h>`, `<lowlevelrwlock.h>`, `<pthread-errnos.h>`, `<bits/kernel-features.h>`, `<tcb-offsets.h>`. Defines or overrides `VSYSCALL_ADDR_vgettimeofday`, `VALREG`. Depends on `lowlevellock`/futex primitives and architecture atomic operations.

## Integration Points
Compiled only for the selected x86_64 sysdeps path and tied into the pthread/NPTL object list by Makefile fragments.

## Risks
Reader/writer fairness and timed wait handling are encoded in assembly counters; off-by-one counter transitions can starve waiters or corrupt lock ownership.

## Test/Build Signals
Runtime signals should come from NPTL tests covering contention, cancellation, process-shared futexes, timed waits, robust/PI paths where applicable, and architecture assembly compilation.
