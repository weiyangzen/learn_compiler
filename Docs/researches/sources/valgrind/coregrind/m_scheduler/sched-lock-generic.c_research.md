# Research: sources/valgrind/coregrind/m_scheduler/sched-lock-generic.c

## Purpose
This file implements the default generic scheduler lock. It wraps the pipe-backed `vg_sema_t` token scheme in the `sched_lock_ops` interface used by the scheduler lock dispatcher.

## Important APIs and Data Structures
The implementation-specific `struct sched_lock` contains a single `vg_sema_t sema`. Local functions implement the `sched_lock_ops` methods: `get_sched_lock_name`, `create_sched_lock`, `destroy_sched_lock`, `get_sched_lock_owner`, `acquire_sched_lock`, and `release_sched_lock`. The exported table is `ML_(generic_sched_lock_ops)`.

## Control Flow
Creation allocates a `sched_lock` with `VG_(malloc)` and initializes its semaphore. Acquisition calls `ML_(sema_down)(&p->sema, False)`, blocking until the pipe token is available. Release calls `ML_(sema_up)(&p->sema, False)`, returning the token to the pipe. Destruction deinitializes the semaphore and frees the wrapper object.

## Dependencies
The file depends on core allocation helpers, the private semaphore API, and the scheduler lock public/implementation headers. It relies on `sema.c` for the actual blocking and ownership mechanics.

## Integration Points
`sched-lock.c` uses `ML_(generic_sched_lock_ops)` as the default implementation table. `scheduler.c` indirectly uses this implementation for `the_BigLock` when fair scheduling is disabled, unsupported, or not selected.

## Risks
The file-level comment says the generic implementation does not guarantee fair scheduling on multicore systems. It is simpler and portable, but runnable threads may not be scheduled fairly under contention. It also inherits all pipe semaphore risks, including file descriptor availability and correct cleanup after fork or teardown.

## Test and Build Signals
The implementation should compile on all supported OSes because it is the default fallback. Runtime signals include the scheduler reporting the `"generic"` lock implementation, correct BigLock serialization under multi-threaded clients, and no recursive-acquire or wrong-owner assertions from `sema.c`.
