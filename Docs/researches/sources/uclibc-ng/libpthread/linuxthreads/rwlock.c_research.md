# Research: sources/uclibc-ng/libpthread/linuxthreads/rwlock.c

## Purpose
Implements pthread read-write locks and rwlock attributes with reader-preference and writer-preference behavior.

## Important APIs/Data Structures
Uses `pthread_rwlock_t fields __rw_lock`, `__rw_readers`, `__rw_writer`, `__rw_read_waiting`, `__rw_write_waiting`, `__rw_kind`, `and __rw_pshared. Per-thread recursive read tracking uses pthread_readlock_info`, `p_readlock_list`, `p_readlock_free`, `and p_untracked_readlock_count`.

## Control Flow
Read locking checks whether the caller already holds a read lock, then waits while a writer or preferred waiting writer blocks admission. Write locking waits until no readers and no writer. Unlock releases either writer or reader state, restarting all readers or one writer depending on preference and queue state. Attribute functions store process-sharing and lock-kind preferences.

## Dependencies
Depends on `internals.h`, `queue.h`, `spinlock.h`, `restart.h`, malloc/free, and per-thread descriptor fields.

## Integration Points
The manager frees per-thread readlock tracking lists during `pthread_free`. Queue helpers and restart signals provide waiter scheduling.

## Risks
Recursive read-lock tracking is deliberately conservative when allocation fails. Writer-preference behavior depends on accurately tracking existing read locks. Unlock does not associate every read unlock with ownership unless writer preference tracking is active.

## Test/Build Signals
Test concurrent readers, writer exclusion, try-lock errors, writer preference with recursive readers, unlock error cases, attr get/set including invalid kind, and thread exit while read locks are held.
