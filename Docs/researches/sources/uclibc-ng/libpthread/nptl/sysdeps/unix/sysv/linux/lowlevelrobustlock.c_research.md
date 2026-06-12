# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/lowlevelrobustlock.c

## Purpose
- Robust futex lock wait implementation for NPTL mutexes that must recover from owner death.

## Important APIs/Data Structures
- Defines robust lock wait helpers declared in `lowlevellock.h`, including owner-died handling around futex state bits.

## Control Flow
- Loops on the futex owner field, marks waiter state, waits through futex, and returns status when `FUTEX_OWNER_DIED` or acquisition conditions are observed.

## Dependencies
- Depends on low-level lock macros, futex constants, atomic operations, errno values, and robust mutex state conventions.

## Integration Points
- Used by robust pthread mutex implementations and timed robust locking paths.

## Risks
- Incorrect handling of `FUTEX_OWNER_DIED` or waiter bits breaks robust mutex recovery and can deadlock after thread death.

## Test/Build Signals
- Signals include robust mutex owner-death, recovery, timed-lock, and pshared robust mutex tests.
