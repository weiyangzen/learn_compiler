# Research: sources/valgrind/drd/drd_mutex.c

## Purpose
`drd_mutex.c` tracks client mutex and spinlock state, validates common mutex API misuse, and creates happens-before edges by creating and combining thread segments on lock/unlock boundaries.

## Important APIs/Data Structures
The file operates on `struct mutex_info` embedded in `DrdClientobj`. Key fields include `mutex_type`, `recursion_count`, `ignore_ordering`, `owner`, `last_locked_segment`, acquisition time, and acquisition context. Public APIs include trace/threshold setters, `DRD_(mutex_init)`, `DRD_(mutex_pre_lock)`, `DRD_(mutex_post_lock)`, `DRD_(mutex_unlock)`, `DRD_(spinlock_init_or_unlock)`, and query/stat helpers.

## Control Flow
Initialization allocates or reuses a client object and reports reinitialization. Before locking, DRD ensures a mutex object exists, checks type, and reports illegal recursive locking for non-recursive mutexes. After successful locking, first acquisition either combines the prior owner segment into the current thread or starts a fresh segment; recursive acquisition only increments the count. Unlock validates ownership, records hold-time violations, saves the latest segment into `last_locked_segment`, and starts a new segment unless ordering is ignored.

## Dependencies
The file depends on `drd_clientobj`, `drd_error`, `drd_thread`, and `drd_segment` behavior through client-object storage, error reporting, segment references, and vector-clock updates. It also uses Valgrind timing, stack/IP, and thread APIs.

## Integration Points
Pthread and Qt intercepts send mutex lifecycle and lock/unlock client requests that land in this module. Condition-variable logic depends on `mutex_post_lock(..., post_cond_wait=True)` after wait reacquisition. Spinlock intercepts reuse mutex state with `mutex_type_spinlock`.

## Risks
Type discovery can be platform-dependent, so unknown or wrong mutex types may generate false errors. The module asserts if a mutex type changes after initialization. `ignore_ordering` suppresses happens-before modeling, useful for internal wrapper mutexes but dangerous if applied to application synchronization.

## Test/Build Signals
Useful tests cover normal, recursive, error-checking, default, spinlock, unlock-by-nonowner, destroy-locked, reinitialize, and hold-threshold cases. Build signals include the availability of `DrdClientobj` layout assumptions: the mutex member must be at offset zero.
