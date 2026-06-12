# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/x86_64/lowlevelrobustlock.S

## Purpose
Implements or declares low-level futex-backed locking primitives for x86_64, including timed waits and wakeups.

## Important APIs/Data Structures
Exposes/implements `__lll_robust_lock_wait`, `__lll_robust_timedlock_wait`. Key macros/constants include `FUTEX_WAITERS`, `FUTEX_OWNER_DIED`, `LOAD_FUTEX_WAIT`, `LOAD_FUTEX_WAIT_ABS`, `VSYSCALL_ADDR_vgettimeofday`. Important data structures are futex words embedded in pthread synchronization objects and TCB cancellation fields where needed.

## Control Flow
Fast paths use compare/exchange or atomic instructions in macros/assembly; contended paths issue futex waits, timed waits, or wakes with private/shared flag handling and errno conversion.

## Dependencies
Includes `<sysdep.h>`, `<pthread-errnos.h>`, `<lowlevellock.h>`, `<lowlevelrobustlock.h>`, `<bits/kernel-features.h>`. Defines or overrides `FUTEX_WAITERS`, `FUTEX_OWNER_DIED`, `LOAD_FUTEX_WAIT`, `LOAD_FUTEX_WAIT_ABS`, `VSYSCALL_ADDR_vgettimeofday`. Depends on `lowlevellock`/futex primitives and architecture atomic operations.

## Integration Points
Used by mutexes, condition variables, semaphores, barriers, once, rwlocks, and internal locks throughout NPTL.

## Risks
Low-level locks are shared infrastructure. Memory ordering, futex op constants, timeout conversion, and robust-owner bits must match the kernel ABI exactly.

## Test/Build Signals
Runtime signals should come from NPTL tests covering contention, cancellation, process-shared futexes, timed waits, robust/PI paths where applicable, and architecture assembly compilation.
