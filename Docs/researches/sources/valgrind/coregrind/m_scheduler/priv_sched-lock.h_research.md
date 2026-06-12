# Research: sources/valgrind/coregrind/m_scheduler/priv_sched-lock.h

## Purpose
This private scheduler header exposes the internal scheduler-lock API used by `scheduler.c` without exposing implementation details. It is the BigLock abstraction boundary for creating, selecting, acquiring, releasing, and querying scheduler locks.

## Important APIs and Data Structures
The header forward-declares `struct sched_lock`. `enum SchedLockType` names the selectable implementations: `sched_lock_generic` and `sched_lock_ticket`.

The API consists of `ML_(set_sched_lock_impl)`, `ML_(get_sched_lock_name)`, `ML_(create_sched_lock)`, `ML_(destroy_sched_lock)`, `ML_(get_sched_lock_owner)`, `ML_(acquire_sched_lock)`, and `ML_(release_sched_lock)`.

## Control Flow
The header has no executable flow. Its intended call sequence is: optionally call `ML_(set_sched_lock_impl)` before creating locks, create a lock, acquire/release it around shared scheduler state, query the owner for sanity checks, and destroy it during fork cleanup or teardown.

## Dependencies
It includes `pub_core_basics.h` for `Bool` and `HChar`. The implementations depend on `priv_sched-lock-impl.h`, but users of this header do not need concrete lock layout.

## Integration Points
`scheduler.c` uses this API to manage `the_BigLock`. `sched-lock.c` implements the API by dispatching into the selected `sched_lock_ops` table. Command-line fair-scheduling settings in scheduler initialization select the ticket lock when available.

## Risks
`ML_(set_sched_lock_impl)` must be called before any lock is created; changing implementation after `the_BigLock` exists would produce inconsistent behavior. The API assumes a single owner identity represented by an OS LWP id, so implementations must keep owner tracking consistent with `VG_(gettid)`.

## Test and Build Signals
Builds should verify that all declarations match `sched-lock.c`. Runtime signals include startup messages reporting the selected implementation, failure when fair scheduling is explicitly requested but unsupported, and scheduler sanity checks confirming the running thread owns the BigLock.
