# Research: sources/valgrind/helgrind/hg_lock_n_thread.h

## Purpose

`hg_lock_n_thread.h` defines Helgrind's central thread and lock records plus the public sanity-check API for those records. The data model is intentionally compact because `Thread` objects are never freed and their addresses serve as unique Helgrind thread identifiers, while `Lock` objects can be live tracked objects or persistent copies stored in error reports.

## Important APIs and Data Structures

- Magic constants:
  - `Thread_MAGIC` marks valid `Thread` records.
  - `LockN_MAGIC` marks normal nonpersistent locks tracked from live client memory.
  - `LockP_MAGIC` marks persistent copied locks used after live lock storage may disappear.
- `typedef WordSet WordSetID` defines lockset handles. The header documents that IDs must be small integers from zero because 32-bit encodings are used in libhb history records.
- `SO` is an abstract synchronization object exported by libhb.
- `Thr` and `ThrID` are abstract libhb thread records and their compact integer identifiers. `Thr` objects are allocated and leaked, with a one-to-one mapping to `ThrID`.
- `struct Thread` stores administrative linkage, magic, libhb thread pointer, current Valgrind core `ThreadId`, held locksets (`locksetA` and `locksetW`), creation context, announcement/error-message metadata, stack-pointer fixup state, and nesting counters for thread creation and synchronization functions.
- `get_admin_threads()` exposes Helgrind's administrative thread list so libhb can visit all Helgrind thread records.
- `enum LockKind` classifies locks as possibly recursive mutexes (`LK_mbRec`), definitely nonrecursive mutexes (`LK_nonRec`), or read-write locks (`LK_rdwr`).
- `struct Lock` stores list links, a persistence hash key, magic, appearance/acquisition execution contexts, associated libhb `SO`, guest address, kind, explicit-initialization status, current write/read mode, and a `WordBag` of holding threads.
- `Lock_INVALID` is a sentinel pointer value distinct from real lock pointers.
- `HG_(is_sane_Thread)`, `HG_(is_sane_LockP)`, `HG_(is_sane_LockN)`, and `HG_(is_sane_LockNorP)` are declared for invariant checks implemented in `hg_lock_n_thread.c`.

## Control Flow

This header is declarative, but it defines the state transitions expected by Helgrind's implementation. A live thread begins with a valid `coretid`, accumulates held locks in `locksetA`, records write-held locks in `locksetW`, and later has `coretid` set to `VG_INVALID_THREADID` when the logical thread exits. The `Thread` object itself remains allocated so its address remains a stable identity.

A normal lock starts as a `LockN_MAGIC` object tied to a guest address and libhb synchronization object. When acquired, `heldBy` becomes a non-empty bag of owning threads, `heldW` indicates write versus read mode, and `acquired_at` records the most recent unheld-to-held transition. When released completely, `heldBy` and `acquired_at` return to `NULL`, with `heldW` normalized to false.

When a lock must be retained in an error object, it is copied and its magic becomes `LockP_MAGIC`. That persistent copy is independent from the normal live lock collection, which may be freed when the client memory becomes inaccessible.

## Dependencies

The header assumes the surrounding Helgrind/Valgrind type universe is already available: `WordSet`, `UInt`, `ThreadId`, `ExeContext`, `Bool`, `Word`, `Int`, `ULong`, `Addr`, and `WordBag`. It also depends on platform configuration such as `VGO_solaris` for the optional `bind_guard_flag` field.

The abstract `SO` and `Thr` declarations connect this header to libhb without exposing libhb internals. The sanity-check declarations connect to `hg_lock_n_thread.c`.

## Integration Points

`Thread` integrates Helgrind's front-end event handling with libhb's happens-before engine: `hbthr` points into libhb, while `coretid` maps to Valgrind's scheduler-visible thread identity. Locksets (`locksetA`, `locksetW`) are consumed by race detection and error reporting.

`Lock` integrates client-visible synchronization objects with Helgrind's lock-order, lockset, and happens-before state. `guestaddr` maps the lock back to client memory, `hbso` ties normal locks to libhb synchronization objects, and `appeared_at`/`acquired_at` provide execution contexts for diagnostics.

The `explicit_init` flag is an integration point for destroy tracking: it distinguishes locks observed via explicit init calls from inferred/static locks, reducing spurious reports when `--track-destroy` is active.

The nesting fields in `Thread` connect intercept wrappers to race suppression. `pthread_create_nesting_level` suppresses false ordering and memory reports during thread creation internals, and `synchr_nesting` suppresses loads/stores inside synchronization functions operating on primitive synchronization objects.

## Risks

`Thread` records are intentionally leaked. That simplifies identity management but means any added fields increase memory cost for programs that create many threads.

The `coretid` field is not a stable logical identity after a thread exits because the Valgrind core can reuse `ThreadId` values. Code must use `Thread *` or libhb identity for logical thread uniqueness.

`WordSetID` has an external encoding constraint: IDs must remain small integers starting at zero. Changes to wordset allocation or encoding can break libhb history records.

`Lock` lifetime is split between live normal locks and persistent copies. Storing normal `Lock *` pointers in long-lived errors would be unsafe because live locks can be freed when client memory becomes `NoAccess`; persistent copies avoid that at the cost of requiring careful magic and `hbso` handling.

The `heldBy` contract is precise. Nonrecursive mutexes cannot be read-held and can only have one total writer. Recursive mutexes still cannot be read-held, but may have repeated write holds by one thread. Rwlocks may have multiple read holders but only one total writer. Violating these rules corrupts both diagnostics and race reasoning.

## Test/Build Signals

Build signals include successful compilation of Helgrind modules that include this header under Linux, Darwin, FreeBSD, and Solaris configurations, especially where the Solaris-only field changes `Thread` layout.

Runtime signals include sanity checks passing for thread creation/exit, recursive and nonrecursive mutexes, rwlocks in read and write modes, lock destruction, copied lock error reports, and destroy tracking for inferred versus explicitly initialized locks. Error reports should continue to show meaningful `appeared_at`, `acquired_at`, creation, and thread reference information after live lock storage has been reclaimed.
