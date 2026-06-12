# Research: sources/uclibc-ng/libpthread/linuxthreads/mutex.c

## Purpose
Implements POSIX mutex operations, mutex attributes, and `pthread_once` for LinuxThreads.

## Important APIs/Data Structures
Provides `pthread_mutex_init/destroy/trylock/lock/timedlock/unlock`, `mutex attribute getters/setters`, `and pthread_once. Uses pthread_mutex_t fields __m_lock`, `__m_kind`, `__m_owner`, `and __m_count; once_masterlock`, `once_finished`, `and fork_generation` drive once-only execution.

## Control Flow
Mutex functions branch by kind: adaptive uses direct fastlocks, recursive tracks owner/count, error-check detects self-lock and non-owner unlock, and timed uses alternate fastlocks. `pthread_once` checks for `DONE` without locking, then serializes through `once_masterlock`, marks `IN_PROGRESS`, runs the initializer under a cleanup handler, sets `DONE`, and broadcasts waiters.

## Dependencies
Depends on `spinlock.h fastlock/alt-lock APIs`, `restart.h`, `queue.h`, `condition variables`, `and descriptor access through thread_self`.

## Integration Points
Used throughout LinuxThreads for internal locks, atfork state, TSD key protection, and stdio/malloc lock coordination. `ptfork.c` calls the fork hooks to reset once state in the child.

## Risks
Mutex kind semantics are subtle, especially owner updates and timedlock return conventions. `pthread_once` relies on memory barriers and generation bits to survive fork and cancellation.

## Test/Build Signals
Test all mutex kinds, timedlock timeout/success, recursive count behavior, error-check errors, pshared `ENOSYS`, cancellation during `pthread_once`, and fork while an initializer is in progress.
