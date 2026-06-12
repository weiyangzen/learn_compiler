# Research: sources/valgrind/helgrind/hg_lock_n_thread.c

## Purpose

`hg_lock_n_thread.c` implements sanity checks for Helgrind's core `Thread` and `Lock` records. It does not allocate or mutate thread/lock state; instead, it validates structural invariants that other Helgrind modules rely on when reasoning about ownership, lock kind, persistent versus normal locks, and read/write holding mode.

## Important APIs and Data Structures

- `HG_(is_sane_Thread)(Thread *thr)` returns true only for non-null thread records carrying `Thread_MAGIC`.
- `HG_(is_sane_LockP)(Lock *lock)` validates a persistent copied lock: it must have `LockP_MAGIC`, no associated happens-before synchronization object (`hbso == NULL`), and valid base lock state.
- `HG_(is_sane_LockN)(Lock *lock)` validates a normal live lock: it must have `LockN_MAGIC`, an associated `hbso`, and valid base lock state.
- `HG_(is_sane_LockNorP)(Lock *lock)` validates the shared base lock invariants without requiring persistent or normal ownership of `hbso`.
- `is_sane_Bag_of_Threads()` iterates a `WordBag` and ensures every element is a sane `Thread *` with positive multiplicity.
- `is_sane_Lock_BASE()` validates common `Lock` fields: magic, kind, `heldBy`/`acquired_at` consistency, non-empty holder bags, read/write mode, and allowed multiplicity for each lock kind.

The checked structures are declared in `hg_lock_n_thread.h`: `Thread`, `Lock`, `LockKind`, `WordSetID`, `SO`, and `Thr`.

## Control Flow

Thread validation is a direct null and magic-number check. Lock validation starts in one of the exported functions and then delegates to `is_sane_Lock_BASE()`.

`is_sane_Lock_BASE()` first rejects null locks or locks without either normal or persistent magic. It then accepts only the known lock kinds: `LK_mbRec`, `LK_nonRec`, and `LK_rdwr`. For unheld locks, it requires `heldBy == NULL`, `acquired_at == NULL`, and an arbitrary normalized `heldW == False`.

For held locks, it requires `acquired_at != NULL`, a non-empty holder bag, and a valid bag of sane thread pointers. If the lock is write-held, nonrecursive mutexes and rwlocks must have exactly one total holder; multi-acquire recursive mutexes are allowed only through the weaker base rule because recursive holdings can appear multiple times for one unique thread. If the lock is read-held, it must be an rwlock.

The persistent and normal exported checks add one more distinction after the base check: persistent copied locks are detached from `hbso`, while normal live locks must still have one.

## Dependencies

This file depends on Valgrind public tool headers for basic types, libc helpers, assertions, execution contexts, thread IDs, and word bags/maps: `pub_tool_basics.h`, `pub_tool_libcbase.h`, `pub_tool_libcassert.h`, `pub_tool_execontext.h`, `pub_tool_threadstate.h`, and `pub_tool_wordfm.h`.

It also depends on Helgrind-local definitions from `hg_basics.h`, `hg_wordset.h`, and `hg_lock_n_thread.h`. The `WordBag` API used here comes through Valgrind word-map support, including `VG_(initIterBag)`, `VG_(nextIterBag)`, `VG_(doneIterBag)`, `VG_(isEmptyBag)`, and `VG_(isSingletonTotalBag)`.

## Integration Points

These sanity functions are shared assertions for the broader Helgrind lock/thread model. Other modules can call them before or after operations that create threads, acquire locks, release locks, copy locks into persistent error records, or destroy live lock objects.

The functions integrate tightly with the layout contract in `hg_lock_n_thread.h`: `Thread_MAGIC`, `LockN_MAGIC`, `LockP_MAGIC`, `LockKind`, `heldBy`, `heldW`, `acquired_at`, and `hbso` all have explicit meanings checked here. They also enforce the distinction documented in the header between normal locks tracked in live memory and persistent lock copies retained in error reports.

## Risks

The checks encode semantic invariants, not just shape checks. If the lock implementation changes valid ownership rules without updating this file, assertions elsewhere could reject valid states or fail to catch corrupt ones.

The recursive mutex rule depends on bag semantics: recursive write holdings can have more than one total count but should still represent one unique holder. This file checks total singleton only for nonrecursive mutexes and rwlocks; callers must preserve the stronger recursive uniqueness invariant when manipulating `heldBy`.

`heldBy`, `heldW`, and `acquired_at` must stay synchronized. A partially updated lock state during acquire/release could temporarily fail these checks if validation is called at the wrong point.

Persistent lock copies intentionally have `hbso == NULL`; normal live locks require `hbso != NULL`. Mixing those object lifetimes would break error reporting or happens-before integration.

## Test/Build Signals

Build signals are straightforward: the file should compile with the Helgrind headers that define `Thread`, `Lock`, `WordBag`, and magic constants.

Runtime signals come from Helgrind assertion paths and regression tests that exercise mutex, recursive mutex, rwlock, lock destruction, and error-report persistence. Useful failure signals include sanity-check rejection of empty holder bags, read-held non-rw locks, write-held rwlocks with multiple total holders, missing `acquired_at` for held locks, non-null `acquired_at` for unheld locks, normal locks without `hbso`, or persistent locks still carrying `hbso`.
