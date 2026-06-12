# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/x86_64/lowlevellock.S

## Purpose
Implements or declares low-level futex-backed locking primitives for x86_64, including timed waits and wakeups.

## Important APIs/Data Structures
Exposes/implements `__lll_lock_wait_private`, `__lll_lock_wait`, `__lll_timedlock_wait`, `__lll_unlock_wake_private`, `__lll_unlock_wake`, `__lll_timedwait_tid`. Key macros/constants include `LOAD_PRIVATE_FUTEX_WAIT`, `LOAD_PRIVATE_FUTEX_WAKE`, `LOAD_FUTEX_WAIT`, `LOAD_FUTEX_WAIT_ABS`, `LOAD_FUTEX_WAKE`. Important data structures are futex words embedded in pthread synchronization objects and TCB cancellation fields where needed.

## Control Flow
Fast paths use compare/exchange or atomic instructions in macros/assembly; contended paths issue futex waits, timed waits, or wakes with private/shared flag handling and errno conversion.

## Dependencies
Includes `<sysdep.h>`, `<pthread-errnos.h>`, `<bits/kernel-features.h>`, `<lowlevellock.h>`, `<tcb-offsets.h>`. Defines or overrides `LOAD_PRIVATE_FUTEX_WAIT`, `LOAD_PRIVATE_FUTEX_WAKE`, `LOAD_FUTEX_WAIT`, `LOAD_FUTEX_WAIT_ABS`, `LOAD_FUTEX_WAKE`. Depends on `lowlevellock`/futex primitives and architecture atomic operations.

## Integration Points
Used by mutexes, condition variables, semaphores, barriers, once, rwlocks, and internal locks throughout NPTL.

## Risks
Low-level locks are shared infrastructure. Memory ordering, futex op constants, timeout conversion, and robust-owner bits must match the kernel ABI exactly.

## Test/Build Signals
Runtime signals should come from NPTL tests covering contention, cancellation, process-shared futexes, timed waits, robust/PI paths where applicable, and architecture assembly compilation.
