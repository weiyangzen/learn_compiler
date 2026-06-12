# Research: sources/valgrind/drd/drd_rwlock.c

## Purpose
`drd_rwlock.c` tracks reader-writer lock state, reports rwlock API misuse, and models reader/writer happens-before edges with per-thread segment references.

## Important APIs/Data Structures
Each `struct rwlock_info` owns an ordered set of `rwlock_thread_info` records keyed by `DrdThreadId`. Per-thread records track read and write nesting plus latest read-unlock and write-unlock segments. Public APIs include trace/threshold setters, pre/post init/destroy, pre/post read lock, pre/post write lock, pre-unlock, and segment-creation statistics.

## Control Flow
Initialization creates a client object and an `OSet` for per-thread records. Read locking reports writer-recursion by the same thread; successful first read acquisition starts a new segment and combines prior writer segments from other threads. Write locking reports recursive writer locking; successful acquisition starts a new segment and combines both prior writer and reader unlock segments from other threads. Unlock decrements the relevant nesting count, checks shared/exclusive hold thresholds, saves the current latest segment in the read or write slot, and creates a new segment.

## Dependencies
The file depends on `drd_clientobj`, `drd_thread`, `drd_segment`, `drd_vc`, `drd_error`, Valgrind ordered sets, allocation APIs, timing, and thread/IP helpers.

## Integration Points
Pthread and Solaris rwlock intercepts call this module through DRD client requests. User-defined rwlocks share the same implementation through `RwLockT`, with type checks preventing accidental mixing between POSIX and user-defined locks.

## Risks
The helper functions `rwlock_is_rdlocked` and `rwlock_is_wrlocked` return after inspecting the first set entry, so correctness depends on ordered-set contents and cleanup behavior. The code asserts that no writer is active during read post-lock, and recursive writer lock is considered misuse. Hold-time accounting is stored at the lock object level, so overlapping readers can make attribution coarse.

## Test/Build Signals
Tests should include multiple readers, writer after readers, reader after writer, recursive writer attempts, destroy-locked, reinitialization, threshold reports, and user-vs-pthread type mismatches. Build depends on `DrdClientobj.rwlock` being offset zero and Valgrind `OSetGen` availability.
