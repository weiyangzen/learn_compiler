# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/x86_64/lowlevellock.h

## Purpose
Implements or declares low-level futex-backed locking primitives for x86_64, including timed waits and wakeups.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol. Key macros/constants include `_LOWLEVELLOCK_H`, `LOCK_INSTR`, `LOCK`, `FUTEX_WAIT`, `FUTEX_WAKE`, `FUTEX_CMP_REQUEUE`, `FUTEX_WAKE_OP`, `FUTEX_LOCK_PI`, `FUTEX_UNLOCK_PI`, `FUTEX_TRYLOCK_PI`. Important data structures are futex words embedded in pthread synchronization objects and TCB cancellation fields where needed.

## Control Flow
Fast paths use compare/exchange or atomic instructions in macros/assembly; contended paths issue futex waits, timed waits, or wakes with private/shared flag handling and errno conversion.

## Dependencies
Includes `<time.h>`, `<sys/param.h>`, `<bits/pthreadtypes.h>`, `<bits/kernel-features.h>`, `<tcb-offsets.h>`. Defines or overrides `_LOWLEVELLOCK_H`, `LOCK_INSTR`, `LOCK`, `FUTEX_WAIT`, `FUTEX_WAKE`, `FUTEX_CMP_REQUEUE`, `FUTEX_WAKE_OP`, `FUTEX_LOCK_PI`. Depends on `lowlevellock`/futex primitives and architecture atomic operations.

## Integration Points
Used by mutexes, condition variables, semaphores, barriers, once, rwlocks, and internal locks throughout NPTL.

## Risks
Low-level locks are shared infrastructure. Memory ordering, futex op constants, timeout conversion, and robust-owner bits must match the kernel ABI exactly.

## Test/Build Signals
Runtime signals should come from NPTL tests covering contention, cancellation, process-shared futexes, timed waits, robust/PI paths where applicable, and architecture assembly compilation.
