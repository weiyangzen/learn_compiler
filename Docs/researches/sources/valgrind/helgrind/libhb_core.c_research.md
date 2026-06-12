# Research: sources/valgrind/helgrind/libhb_core.c

## Purpose

`libhb_core.c` implements Helgrind's LibHB core: a happens-before engine for tracking thread vector timestamps, synchronization-object message passing, shadow memory state for guest addresses, and race-history metadata. It is a self-contained implementation file that initializes the LibHB runtime, creates `Thr` objects, tracks reads/writes through compressed shadow memory, applies the core memory-state machine, reports races through Helgrind error APIs, and periodically garbage-collects vector timestamp, stack-context, and shadow-memory data.

The file also contains the performance-critical compression and caching layer for shadow memory. Guest addresses map to `SecMap` objects, each containing compressed `LineZ` cache-line representations or full `LineF` representations. A direct-mapped in-memory `Cache` fronts those backing structures, and memory accesses update `SVal` constraints stored at 1-, 2-, 4-, or 8-byte granularity.

## Important APIs and Data Structures

The top-level public API begins at `libhb_init`, `libhb_create`, `libhb_shutdown`, `libhb_async_exit`, `libhb_joinedwith_done`, `libhb_so_alloc`, `libhb_so_dealloc`, `libhb_so_send`, `libhb_so_recv`, `libhb_so_everSent`, `libhb_srange_new`, `libhb_srange_noaccess_NoFX`, `libhb_srange_noaccess_AHAE`, `libhb_srange_get_abits`, `libhb_srange_untrack`, `libhb_get_Thr_hgthread`, `libhb_set_Thr_hgthread`, `libhb_copy_shadow_state`, and `libhb_maybe_GC`. The instrumented fast paths for client memory events are the `zsm_sapply*_f__msmcread` and `zsm_sapply*_f__msmcwrite` functions for 1-, 2-, 4-, 8-, and arbitrary-length accesses.

`Thr` is the LibHB thread object. It owns read and write vector timestamp IDs (`viR`, `viW`), lifecycle flags (`llexit_done`, `joinedwith_done`), a compact `ThrID`, a per-thread `Filter`, a pointer back to Helgrind's `Thread`, optional history-level-1 scalar-clock stack records, and an embedded cached `RCEC` stack trace. `SO` is the synchronization object carrying sender read/write clocks and an admin list link. `ScalarTS`, `VTS`, `VtsID`, and `VtsTE` implement sparse vector clocks, canonicalization, ID assignment, reference counts, GC, and pruning of dead-thread clock components.

`SVal` is a 64-bit shadow value. Constraint values `C(Rmin,Wmin)` pack two `VtsID`s; special tag values represent `SVal_NOACCESS` and `SVal_INVALID`. `SVal__rcinc` and `SVal__rcdec` forward reference-count changes to the two packed vector timestamp IDs. The code relies on `SVal_INVALID` never being stored as normal shadow state.

Shadow memory is built from `CacheLine`, `LineZ`, `LineF`, `SecMap`, and `Cache`. Each `CacheLine` stores implicit trees over 8-byte chunks using descriptor bits (`TREE_DESCR_*`) plus `SVal` nodes. `LineZ` uses a four-entry dictionary plus two-bit indexes for compressed cache lines, while `LineF` stores a full per-byte `SVal` array. `map_shmem` maps rounded guest-address sections to `SecMap*`, `cache_shmem` caches hot lines, and small caches/free lists reduce `SecMap` and `LineF` allocation churn.

Race-history data is split into reference-counted execution contexts (`RCEC`) and address-keyed old references (`OldRef`). `contextTab` interns stack traces by hash and frame equality. `oldrefHT`, with an MRU/LRU list, stores bounded conflict-cache entries keyed by address and disambiguated by `TSW` (thread, size, writeness). `libhb_event_map_lookup` and `libhb_event_map_access_history` expose this history to error reporting.

## Control Flow

Initialization starts in `libhb_init`. It validates packing assumptions, installs stacktrace callbacks, creates the temporary max-sized VTS buffer, initializes very-dead-thread tables, VTS canonicalization structures, the event map, VtsID caches, and compressed shadow memory, then creates the root `Thr` with singleton read/write clocks and increments their references.

Thread creation with `libhb_create` allocates a child `Thr`, derives child read/write clocks by ticking the parent's clocks at the child's index, clears the child's filter, then ticks the parent clocks and records a history-level-1 segment marker. `libhb_Thr_resumes` clears the running thread's filter and lazily records the first history marker if needed. `libhb_async_exit` marks low-level thread exit, invalidates cached stack state, frees the filter, and may declare the thread very dead. `libhb_joinedwith_done` marks join completion and also triggers very-dead declaration when possible; `VTS__declare_thread_very_dead` clears the dead thread clocks and queues the thread ID for pruning.

Synchronization sends and receives model happens-before edges through `SO`. `libhb_so_send` stores or joins the sender's clocks into the object depending on strong/weak send, then ticks the sender clocks and clears its filter. `libhb_so_recv` joins the object's read clock into the receiver's read clock and, for strong receives, joins the object's write clock into the receiver's write clock; it then clears the receiver filter and records a history marker.

For memory reads/writes, front-end functions such as `zsm_sapply32_f__msmcread` consult the per-thread `Filter`. A filter hit means the same thread and access kind already reached a stable state for that address and can skip the expensive shadow-memory update. A miss calls the underlying `zsm_sapply*__msmcread/msmcwrite`, which fetches the relevant `CacheLine`, pulls the implicit tree down to the required granularity if necessary, obtains the old `SVal`, and computes the new `SVal` through `msmcread` or `msmcwrite`.

The core memory-state machine checks vector-clock ordering. Reads require stored `Rmin <= thread.viR`; if true, the write-min constraint is joined with `thread.viW`. Writes require stored `Wmin <= thread.viW`; if true, both constraints become the writer's write clock. Failed checks still apply the same state update but call `record_race_info`, which reports through `HG_(record_error_Race)` and may find history-level-1 segment stacks. At history level 2 or higher, changed constraints bind access history through `event_map_bind`.

Memory range APIs set or query shadow state. `libhb_srange_new` marks new addressable memory with `C(thr->viW,thr->viW)` and clears the filter range. `libhb_srange_noaccess_AHAE` and `libhb_srange_untrack` mark ranges as `SVal_NOACCESS`, using direct SecMap manipulation for large ranges and pushing fully no-access SecMaps onto a freelist. `libhb_copy_shadow_state` byte-copies shadow state for realloc-like moves and clears the destination filter range.

Garbage collection is centralized in `libhb_maybe_GC`. It discards unreferenced RCECs when the context table is large and sparse, flushes the shadow cache before VTS GC so VtsID reference counts are exact, frees zero-reference VTS table entries, optionally prunes dead thread components from every VTS and remaps all VtsIDs in shadow memory, live `Thr`s, and live `SO`s, and scan-GCs all-noaccess SecMaps when thresholds are reached.

## Dependencies

This file depends heavily on Valgrind tool APIs: allocation and pools (`pub_tool_mallocfree.h`, `pub_tool_poolalloc.h`), assertions and libc helpers, address-space shadow allocation, `WordFM`, `XArray`, hashtable, stacktrace and execution-context creation, debug info, gdbserver, options, and thread-state helpers. It uses the `VG_` and `HG_` namespaces throughout.

Helgrind-local dependencies include `hg_basics.h`, `hg_wordset.h`, `hg_lock_n_thread.h`, `hg_errors.h`, and the public `libhb.h`. Important external integration points visible in this file include `Thread`, `get_admin_threads`, `WordSetID`, `HG_(record_error_Race)`, `HG_(clo_history_level)`, `HG_(clo_vts_pruning)`, `HG_(clo_conflict_cache_size)`, `HG_(clo_delta_stacktrace)`, `HG_(clo_sanity_flags)`, and the stacktrace callbacks supplied to `libhb_init`.

The code also depends on Valgrind core register-shadow helpers for cached stack validity (`VG_(get_SP_s1)` and `VG_(set_SP_s1)`), instruction pointer and stack pointer accessors, current debug-info epoch, and platform-specific handling for `VGP_x86_linux` syscall helper frames.

## Integration Points

The primary callers are Helgrind instrumentation and intercept layers. They create and bind `Thr` objects to Helgrind `Thread`s, announce synchronization events through `libhb_so_send/recv`, announce memory lifetime changes through `libhb_srange_*`, and route instrumented memory accesses to the `zsm_sapply*_f__msmc*` functions.

Race reporting integrates with `hg_errors.h` through `HG_(record_error_Race)`. The file deliberately defers history-level-2 conflict lookup until error deduplication decides the race will be retained; `libhb_event_map_lookup` can then retrieve a recent conflicting access, stack context, thread, access size, writeness, and held-write-lock set.

Synchronization object lifetime is internally tracked through the global `admin_SO` list so VTS pruning can remap clocks stored in live objects. Thread lifetime is integrated through `get_admin_threads()` so pruning can remap clocks in live threads and skip very-dead ones.

Stats and diagnostics integrate with `VG_(clo_stats)`, `VG_(clo_verbosity)`, stacktrace printing, and optional sanity flags. `libhb_shutdown` is mostly a reporting function and prints compressed-shadow-memory, VTS, filter, memory-state-machine, event-map, and stack-context statistics.

## Risks

Reference-count correctness depends on flushing `cache_shmem` before inspecting VtsID counts. The comments explicitly note that SVal reference counts can be inaccurate while cache lines are dirty; VTS GC and pruning therefore require `zsm_flush_cache`. Any new path that frees/remaps VTS IDs without flushing risks dangling VtsIDs or premature reclamation.

The compressed shadow-memory invariants are dense and easy to break. `CacheLine` descriptors must agree with tree slots, `LineZ` dictionaries must never expose `SVal_INVALID` as a real value, and transitions between Z and F representations must pair `rcinc_Line*` and `rcdec_Line*` correctly. Large noaccess paths bypass the cache and must invalidate matching cache lines and small SecMap caches to avoid stale writes resurrecting old state.

Clock packing has hard limits. `ThrID` starts at 1024 and must fit in `SCALARTS_N_THRBITS`; scalar timestamps fit in the remaining bits. Exceeding either limit aborts the run. The `TSW` bitfield also relies on `SCALARTS_N_THRBITS <= 27` so size and writeness fit in a `UInt`.

The filter is a correctness-sensitive optimization. Filters must be cleared when thread clocks change and when memory ranges are created, untracked, copied, or made noaccess. Missing a filter clear could skip a memory-state-machine update after a clock transition and hide a race.

RCEC caching trades stacktrace cost for complexity. Cached stack validity depends on shadow SP state, platform unwind quirks, IP patching, and invalidation after low-level exit. Debug-only checking enumerates known unwind mismatch reasons, which suggests stack histories can be fragile around PLT frames, exit handlers, special syscall helpers, and partial stack updates.

Event history is bounded by `HG_(clo_conflict_cache_size)` and uses LRU eviction. Race reporting may fail to find an older conflicting access when the cache evicts it. History-level-1 segment stacks are also bounded per thread and may be dropped, leaving reports without older segment bounds.

VTS pruning is broad and invasive. It rebuilds VTS tables and sets, deletes old VTS objects while iterating, remaps VtsIDs in all shadow memory, live threads, and live synchronization objects, and asserts old reference counts fall to zero. Any new owner of VtsIDs must be added to the remapping sweep.

## Test and Build Signals

The file contains many compile-time checks: `STATIC_ASSERT` validates `ScalarTS`, `TSW`, `Thr_n_RCEC`, `WordSetID`, and line/cache geometry. Runtime invariants are guarded by `tl_assert`, with optional expensive checks behind `CHECK_MSM`, `CHECK_CEM`, and `CHECK_ZSM`. Enabling these macros and rebuilding is the built-in way to stress shadow-value, event-map, and cache-line invariants.

Useful runtime signals are the stats printed by `libhb_shutdown(show_stats=True)`: SecMap allocation and GC counts, cache fetch/writeback/miss counts, cache-line split/pulldown counts, MSM read/write and state-change counts, vector-clock operation and cache miss counts, VTS GC/pruning counts, live/dead thread counts, oldref lookup hit/miss counts, RCEC table chain lengths, and cached-RCEC freshness/update/diff counts.

Functional coverage should exercise thread create/join/exit, strong and weak synchronization sends/receives, aligned and misaligned reads/writes of 1/2/4/8 bytes, arbitrary-length accesses, memory new/noaccess/untrack/copy flows, history levels 1 and 2, conflict-cache eviction, VTS GC/pruning after thread death, and large-range noaccess paths that recycle SecMaps. Build coverage should include normal builds plus debug/sanity configurations that activate `CHECK_*` paths or `HG_(clo_sanity_flags) & SCE_ACCESS`.
