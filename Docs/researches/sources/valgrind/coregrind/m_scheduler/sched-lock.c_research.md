# Research: sources/valgrind/coregrind/m_scheduler/sched-lock.c

## Purpose
This module is the scheduler-lock dispatcher. It chooses the active BigLock implementation and forwards the public private-lock API to the selected `sched_lock_ops` table.

## Important APIs and Data Structures
The static `sched_lock_ops` pointer initially targets `ML_(generic_sched_lock_ops)`. `sched_lock_impl[]` maps `enum SchedLockType` values to implementation tables. `sched_lock_ticket` is only populated when `ENABLE_LINUX_TICKET_LOCK` is defined.

The exported functions are `ML_(set_sched_lock_impl)`, `ML_(get_sched_lock_name)`, `ML_(create_sched_lock)`, `ML_(destroy_sched_lock)`, `ML_(get_sched_lock_owner)`, `ML_(acquire_sched_lock)`, and `ML_(release_sched_lock)`.

## Control Flow
`ML_(set_sched_lock_impl)` validates the requested enum value against `sched_lock_impl[]`; if a non-null implementation exists, it updates the global dispatch pointer and returns true. All other functions immediately call through the currently selected vtable.

## Dependencies
The file includes `config.h` for feature macros, core basics/libc helpers, malloc/free support, and the private scheduler lock headers. It references both generic and ticket lock ops tables but relies on preprocessor gating for optional ticket-lock availability.

## Integration Points
`VG_(scheduler_init_phase1)` calls `ML_(set_sched_lock_impl)(sched_lock_ticket)` when fair scheduling is requested or allowed. `scheduler.c` later creates `the_BigLock` through this dispatcher and uses the forwarded acquire/release functions throughout scheduling.

## Risks
The implementation pointer is global and not protected. The comment on `ML_(set_sched_lock_impl)` states it must be called before any other scheduler-lock function; violating that ordering would be unsafe. A build can expose `sched_lock_ticket` in the enum while omitting its ops table, so callers must honor the false return from `ML_(set_sched_lock_impl)`.

## Test and Build Signals
Build signals include correct conditional compilation with and without `ENABLE_LINUX_TICKET_LOCK`. Runtime signals include startup selection of `"generic"` or `"ticket lock"`, correct error exit when fair scheduling is required but unavailable, and BigLock acquire/release behavior through the selected vtable.
