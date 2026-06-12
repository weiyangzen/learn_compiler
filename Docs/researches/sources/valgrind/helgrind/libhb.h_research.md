# Research: sources/valgrind/helgrind/libhb.h

## Purpose

`libhb.h` declares the public interface for LibHB, Helgrind's library for representing and checking happens-before relationships in concurrent programs. The API lets Helgrind create and retire logical threads, model synchronization through abstract synchronization objects, record checked memory reads and writes, update shadow-memory addressability state, copy shadow state across memory moves, trigger internal garbage collection, and query recorded conflicting-access metadata.

The file is an interface header rather than an implementation unit. It exposes opaque domain objects such as `Thr` and `SO` through pointer-based APIs, while leaving their concrete layout to other Helgrind headers and implementation files.

## Important APIs/Data Structures

- `Thr` represents a LibHB logical thread. The typedef is intentionally not defined in this header; the comment says it now lives in `hg_lock_n_thread.h`.
- `SO` represents an abstract synchronization object. Its concrete definition is also external to this header.
- `libhb_init(get_stacktrace, get_EC)` initializes LibHB and returns the root `Thr*`. The callbacks connect LibHB race reporting to stack-trace and execution-context services supplied by the caller.
- `libhb_shutdown(show_stats)` shuts down the library and optionally prints statistics.
- `libhb_create(parent)`, `libhb_async_exit(exitter)`, and `libhb_joinedwith_done(exitter)` model thread creation, asynchronous exit, and completion of join bookkeeping.
- `libhb_so_alloc()` and `libhb_so_dealloc(so)` allocate and release LibHB synchronization objects.
- `libhb_so_send(thr, so, strong_send)` and `libhb_so_recv(thr, so, strong_recv)` model release/acquire-style synchronization. The `strong_send` and `strong_recv` flags let Helgrind distinguish ordinary mutex behavior from reader-writer lock behavior.
- `libhb_so_everSent(so)` reports whether a synchronization object has ever carried a send event.
- `LIBHB_CWRITE_1/2/4/8/N` and `LIBHB_CREAD_1/2/4/8/N` are checked memory-access macros. They dispatch to size-specific `zsm_sapply*_f__msmcwrite` and `zsm_sapply*_f__msmcread` functions.
- `libhb_srange_new`, `libhb_srange_untrack`, `libhb_srange_noaccess_NoFX`, and `libhb_srange_noaccess_AHAE` update tracking for address ranges. The comments distinguish no-effect noaccess calls from noaccess calls that actually affect shadow state.
- `libhb_srange_get_abits(a, abits, len)` reports addressability for a byte range and can fill an output byte mask.
- `libhb_get_Thr_hgthread(thr)` and `libhb_set_Thr_hgthread(thr, thread)` map a LibHB thread to Helgrind's `Thread` structure.
- `libhb_copy_shadow_state(thr, src, dst, len)` copies shadow state between non-overlapping ranges.
- `libhb_maybe_GC()` gives LibHB a periodic opportunity to collect internal data structures.
- `libhb_event_map_lookup(...)` extracts information about a conflicting recorded access.
- `Access_t` is a callback type used by `libhb_event_map_access_history(a, szB, fn)` to enumerate recorded access history overlapping a range.
- `HG_(get_univ_lsets)()` and `HG_(get_admin_locks)()` are Helgrind integration hooks exported from `hg_main.c`.

## Control Flow

The normal lifecycle starts with `libhb_init`, which supplies stack/context callbacks and returns the root logical thread. Additional logical threads are created with `libhb_create(parent)`, and lifecycle cleanup is reported through `libhb_async_exit` and `libhb_joinedwith_done`.

Synchronization is modeled as message passing through an `SO`. Releasing a mutex or write-held reader-writer lock uses `libhb_so_send` with `strong_send == True`, replacing the synchronization object's vector-clock state with the sender's clock. Releasing a read-held reader-writer lock uses `strong_send == False`, joining the sender's vector-clock state into any state already held by the object. Acquiring a mutex or write lock uses `libhb_so_recv` with `strong_recv == True`, while acquiring a read lock uses `strong_recv == False`, which the comment describes as inducing happens-before ordering only for reads.

Memory access checking is routed through the `LIBHB_CREAD_*` and `LIBHB_CWRITE_*` macros. Call sites choose a fixed-width macro for 1-, 2-, 4-, or 8-byte accesses, or the `_N` form for variable-length ranges. Those macros call the exported `zsm_sapply...` functions that apply checked read/write logic to shadow memory and report races when found.

Memory lifetime updates flow through the `libhb_srange_*` functions. New allocations can be marked as fresh, ranges can be untracked, and deallocation/noaccess transitions can either be ignored or actually applied depending on which noaccess API is used. Shadow state can also be copied for non-overlapping memory moves, and periodic maintenance can be requested with `libhb_maybe_GC`.

When a race or possible conflict needs detail, callers can use `libhb_event_map_lookup` to retrieve execution context, thread, access size, access kind, and lockset information for a specific address range. `libhb_event_map_access_history` walks older-to-newer recorded accesses for an overlapping range through an `Access_t` callback.

## Dependencies

This header depends on Valgrind/Helgrind scalar and domain types that are not declared here, including `Bool`, `Addr`, `UWord`, `SizeT`, `UChar`, `UInt`, `StackTrace`, `ExeContext`, `Thread`, `WordSetID`, `WordSetU`, and `Lock`. It also depends on the `Thr` and `SO` opaque types, which the header notes are now defined in `hg_lock_n_thread.h`.

The memory-access macros depend on the size-specific `zsm_sapply*_f__msmcwrite` and `zsm_sapply*_f__msmcread` symbols being available to translation units that include this header. The final two declarations depend on Helgrind's `HG_` symbol-naming macro and on functions implemented/exported by `hg_main.c`.

## Integration Points

Helgrind integrates with LibHB by calling `libhb_init` during startup and passing callbacks that let LibHB obtain stack traces and execution contexts for race reports. The `Thread*` mapping APIs link LibHB's logical thread object back to Helgrind's thread administration object.

Synchronization wrappers in Helgrind should translate pthread mutex, condition variable, semaphore, barrier, and reader-writer lock events into `SO` allocation/deallocation plus send/receive operations. The strong versus weak send/receive flags are especially important integration points for reader-writer locks, because they encode whether the synchronization should order writes, reads, or both.

Instrumentation for application memory accesses should call the `LIBHB_CREAD_*` and `LIBHB_CWRITE_*` macros, selecting the exact-size variant when possible and the `_N` variant for arbitrary byte ranges. Allocator and memory-state instrumentation should call the `libhb_srange_*` APIs so LibHB's shadow state follows addressability changes.

Race reporting and lockset analysis integrate through `libhb_event_map_lookup`, `libhb_event_map_access_history`, `HG_(get_univ_lsets)`, and `HG_(get_admin_locks)`, which expose recorded access history and Helgrind lock administration data across the LibHB/Helgrind boundary.

## Risks

The strong/weak synchronization flags are subtle. Passing the wrong flag can either invent happens-before edges that hide real races or omit edges that produce false positives, especially for reader-writer locks.

The checked memory-access macros are size-sensitive. Using a fixed-size macro with an incorrect address range, or failing to use the `_N` variant for variable-sized operations, can make race checking incomplete or overly broad.

Addressability APIs distinguish `noaccess_NoFX` from `noaccess_AHAE`. Choosing the ignored form when shadow state must be updated can leave stale state behind; choosing the effective form where the caller expects no effect can discard useful access history.

`libhb_copy_shadow_state` states that overlapping moves are asserted against, so callers must handle overlap before using this low-level copy API.

The header exposes implementation-specific `zsm_sapply...` names and comments that the `hg_main.c` exports are a "horrible tangle." These are signs of tight coupling between LibHB internals and Helgrind, making refactors risky unless both sides are updated together.

## Test/Build Signals

Build coverage should confirm that translation units including `libhb.h` already include or otherwise see the required Valgrind and Helgrind type declarations, including `Thr`, `SO`, `Thread`, `WordSetID`, `WordSetU`, and `Lock`.

Tests or regression runs should exercise ordinary mutex release/acquire, reader-writer lock read-mode and write-mode paths, thread creation/join/exit paths, and checked reads/writes across 1-, 2-, 4-, 8-, and variable-length accesses.

Memory-state tests should cover allocation, untracking, ignored noaccess, effective noaccess, addressability queries through `libhb_srange_get_abits`, and non-overlapping shadow-state copies. Race-reporting tests should validate that `libhb_event_map_lookup` and `libhb_event_map_access_history` return useful execution context, thread, access-size, access-kind, lockset, and chronological history information for conflicting accesses.
