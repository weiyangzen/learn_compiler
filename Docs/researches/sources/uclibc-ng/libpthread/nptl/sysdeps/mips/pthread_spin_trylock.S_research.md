# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/mips/pthread_spin_trylock.S

## Purpose
This file implements or selects the `mips` `pthread_spin_trylock` primitive. Unlike `pthread_spin_lock`, it performs only a nonblocking acquisition attempt and reports contention to the caller.

## Important APIs/Data Structures
- Main API: `pthread_spin_trylock(pthread_spinlock_t *lock)`.
- Return contract: `0` on acquisition, `EBUSY` when already locked.
- Relevant local macros/includes: `_ERRNO_H`, `<sys/asm.h>`, `<sysdep.h>`, `<bits/errno.h>`, `<sgidefs.h>`.

## Control Flow
- The assembly performs one architecture atomic test-and-set/compare-store attempt. On success it returns `0`; on failure it loads `EBUSY` and returns without spinning indefinitely.
- The lock word convention matches the architecture spin-lock implementation: unlocked is `0`, locked is a nonzero/`1` state.

## Dependencies
- Depends on errno definitions (`errno.h`, `bits/errno.h`, or `pthread-errnos.h`) and architecture atomic operations.
- C variants depend on `atomic_exchange_acq`; assembly variants depend on load-linked/store-conditional, exchange, trap compare-exchange, or equivalent instructions.

## Integration Points
- Selected by the architecture/subarchitecture build rules for libpthread.
- Must agree with `pthread_spin_lock`, unlock, and init about lock word polarity and memory ordering.

## Risks
- Returning the wrong errno value or using the wrong polarity would break callers that branch on `EBUSY`.
- Subarchitecture include wrappers can accidentally inherit incompatible macros if build flags change.
- Missing acquire ordering on the successful path can expose stale protected data.

## Test/Build Signals
- Unit tests should verify `trylock` succeeds once on an unlocked lock, returns `EBUSY` while held, and succeeds again after unlock.
- Architecture builds should confirm any included base implementation assembles under the subarchitecture flags.
