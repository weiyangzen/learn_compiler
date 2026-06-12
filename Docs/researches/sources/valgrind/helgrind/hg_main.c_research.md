# Research: sources/valgrind/helgrind/hg_main.c

## Purpose

`hg_main.c` is the central Helgrind Valgrind tool implementation. It registers Helgrind with the Valgrind core, instruments guest memory accesses, receives threading and memory lifecycle callbacks, handles Helgrind client requests from pthread intercept wrappers, maintains Helgrind-side thread/lock metadata, and bridges all of that to `libhb` happens-before tracking.

The file is responsible for converting concrete runtime events, such as mutex lock/unlock, condition-variable wait/signal, semaphore post/wait, barrier waits, thread create/join/exit, malloc/free/realloc, stack growth, mmap/munmap, and ordinary loads/stores, into lockset and vector-clock operations that can report races, pthread API misuse, lock-order inversions, and selected resource lifecycle problems.

## Important APIs and Data Structures

- Tool registration entry points: `hg_pre_clo_init()`, `hg_post_clo_init()`, `hg_instrument()`, `hg_fini()`, `hg_process_cmd_line_option()`, `hg_print_usage()`, `hg_print_debug_usage()`, and `VG_DETERMINE_INTERFACE_VERSION(hg_pre_clo_init)`.
- Core event handlers: `evh__start_client_code()`, `evh__stop_client_code()`, memory lifecycle handlers such as `evh__new_mem*()`, `evh__die_mem*()`, `evh__copy_mem()`, thread handlers such as `evh__pre_thread_ll_create()`, `evh__pre_thread_ll_exit()`, `evh__atfork_child()`, and memory access handlers `evh__pre_mem_read()`, `evh__pre_mem_write()`, plus generated-code helpers `evh__mem_help_cread_*()` and `evh__mem_help_cwrite_*()`.
- Synchronization handlers: `evh__HG_PTHREAD_MUTEX_*`, `evh__HG_PTHREAD_RWLOCK_*`, `evh__HG_PTHREAD_COND_*`, `evh__HG_POSIX_SEM_*`, `evh__HG_PTHREAD_BARRIER_*`, spinlock shims, and user-defined happens-before handlers `evh__HG_USERSO_*`.
- Main metadata collections: `admin_threads`, `admin_locks`, `map_threads`, `map_locks`, `univ_lsets`, `univ_laog`, `map_pthread_t_to_Thread`, `map_cond_to_CVInfo`, `map_sem_to_SO_stack`, `map_barrier_to_Bar`, `map_usertag_to_SO`, and `hg_mallocmeta_table`.
- Important local structures include `CVInfo` for condition variables, `Bar` for barriers, `LAOGLinks` and `LAOGLinkExposition` for the lock-order acquisition graph, `MallocMeta` for replacement malloc metadata, and `GNAT_dmml` for Ada task master/dependent joins.
- Important helper groups include `mk_Thread()`, `mk_LockN()`, `del_LockN()`, `lockN_acquire_writer()`, `lockN_acquire_reader()`, `lockN_release()`, lock/thread sanity checks, `map_locks_lookup_or_create()`, `evhH__post_thread_*_acquires_lock()`, `evhH__pre_thread_releases_lock()`, `generate_quitter_stayer_dependence()`, and `handle_alloc()/handle_free()/hg_cli__realloc()`.

## Control Flow

Startup begins in `hg_pre_clo_init()`, which advertises Helgrind metadata, registers command-line parsing, errors, XML support, client requests, malloc replacements, Valgrind memory/thread tracking callbacks, and the IR instrumentation callback. After options are parsed, `hg_post_clo_init()` initializes `libhb`, optionally initializes the lock-order graph, creates the root Helgrind thread, creates lockset universes, and enables xtree memory profiling when requested.

During execution, `hg_instrument()` walks VEX IR basic blocks and inserts dirty helper calls before loads, stores, guarded loads/stores, CAS, load-linked operations, and dirty helpers with memory effects. `instrument_mem_access()` selects a size-specific read/write helper, optionally guards obvious stack references when stack checking is disabled, and handles stacktrace-cache invalidation state for delta stack traces. The generated helper then calls `LIBHB_CREAD_*` or `LIBHB_CWRITE_*` on the current thread's `Thr`.

Valgrind core memory callbacks map address lifecycle changes into `libhb` shadow-state transitions. New memory is marked `New`; munmap/free paths mark ranges no-access with effect so VTS references can be reclaimed; ordinary stack death is mostly ignored; heap free can optionally be treated as a write before invalidation. Replacement malloc paths keep `MallocMeta` records for diagnostics and xtree reporting, then call the same shadow-memory event handlers.

Thread lifecycle flow maps Valgrind `ThreadId` values to Helgrind `Thread*` and `libhb Thr*` objects. Thread creation clones the parent's happens-before state with `libhb_create()`, records a creation stack, and inserts `map_threads[child]`. Exit reports still-held locks, calls `libhb_async_exit()`, invalidates the core thread mapping, and join events synthesize a happens-before edge from quitter to stayer via a temporary `SO`.

Lock acquisition and release flow is split between low-level lock-state mutation and wrapper-facing validation. Successful lock acquisition calls `evhH__post_thread_w_acquires_lock()` or `evhH__post_thread_r_acquires_lock()`, finds or creates a `Lock`, validates impossible states, receives from the lock's `SO`, checks and updates the lock-order graph, and adds the lock to the thread's all-held and write-held WordSets. Release is handled in pre-unlock handlers because invalid unlock attempts must be diagnosed before pthread validates them; a real release removes the lock from the thread WordSets and sends to the lock `SO`.

Condition variables, semaphores, barriers, and explicit user annotations are modeled as `libhb SO` synchronization objects. Condition-variable signal sends to a per-condvar SO and wait-post receives from it while tracking dynamic mutex binding. Semaphores keep a stack of posted SOs so each successful wait consumes one post. Barriers collect `Thread*` waiters and, when full or resized down to the waiting count, join all participating vector clocks through a temporary SO. User tags map arbitrary words to SOs for client-directed happens-before edges.

Lock-order checking maintains a directed graph where an edge `old -> new` records that `old` was held before acquiring `new`. Before adding a new lock to a thread, `laog__pre_thread_acquires_lock()` searches for a path from the new lock back to any lock already held, reports a lock-order error if found, then adds edges from all currently held locks to the new lock. Lock deletion splices predecessor/successor edges and removes graph records for the deleted lock.

Client requests enter through `hg_handle_client_request()`. User-visible requests clean or untrack address ranges, query addressability bits, and support Ada task joins. Internal requests from intercept wrappers drive pthread mutex/rwlock/condvar/semaphore/barrier/spinlock event handlers, thread creation ignoring scopes, pthread API errors, user happens-before annotations, and GDB monitor commands.

Shutdown in `hg_fini()` emits xtree memory reports, optional speed hints, optional structure sanity checks, optional undestroyed lock reports, and stats including WordSet counters, lock counts, malloc table size, LAOG size, lock acquire/release counts, and `libhb` stats.

## Dependencies

This file depends heavily on Valgrind public tool APIs for basics, assertions, printing, thread state, tool registration, finite maps, hash tables, replacement malloc, machine/layout information, command-line options, xarrays, stack traces, debuginfo, redirection, virtual memory constants, address-space management, pool allocation, address descriptions, xtree, and xtmemory. It also depends on Helgrind-local headers for basics, WordSets, address descriptions, thread/lock structures, error reporting, public client request numbers, and `libhb` vector-clock/shadow-memory operations.

`WordFM`, `XArray`, `Bag`, `VgHashTable`, `PoolAlloc`, `IRSB`, `IRDirty`, `IRStmt`, `IRExpr`, `ThreadId`, `ExeContext`, `DebugInfo`, `DiEpoch`, and `NSegment` are all external Valgrind abstractions used directly. `Thread`, `Lock`, `Thr`, `SO`, `WordSetU`, and `WordSetID` form the key Helgrind/libhb state boundary.

## Integration Points

`hg_main.c` is the integration hub between Valgrind core callbacks, Helgrind intercept wrappers, `hg_errors.c`-style error reporting, `hg_wordset.c` lockset interning, `hg_addrdescr.c` address diagnostics, `hg_lock_n_thread.h` sanity predicates, and `libhb` race detection. It exports `HG_(get_univ_lsets)()`, `HG_(get_admin_locks)()`, `get_admin_threads()`, and `HG_(mm_find_containing_block)()` for other Helgrind components.

Valgrind calls the registered instrumentation function for translated code and calls the registered tracking functions for memory/thread lifecycle events. Intercept wrappers communicate through `_VG_USERREQ__HG_*` request codes. `libhb` calls back through `for_libhb__get_stacktrace()` and `for_libhb__get_EC()` to obtain stack traces and execution contexts for race reports.

The GDB monitor command handler exposes runtime inspection commands for locks, access history, and xtree memory output. Replacement malloc hooks integrate with Valgrind client allocation and keep enough metadata for Helgrind error messages and xtree memory profiling.

## Risks

Thread identity handling has explicit root-thread assumptions and kludges around invalid running thread IDs during startup. Reusing core thread IDs depends on clearing `map_threads` at exactly the right time, and join handling assumes intercept wrappers and low-level exit notifications arrive in a compatible order.

Lock metadata must stay consistent across `Lock.heldBy`, `Thread.locksetA`, `Thread.locksetW`, `map_locks`, `admin_locks`, and `libhb SO` state. Destroying or reinitializing synchronization objects at reused addresses is risky; the file contains compensating logic for mutex/rwlock type replacement and optional destroy tracking.

The lock-order graph uses interned WordSets and manual garbage collection. Deleting locks rewrites graph connectivity and can lose exposition information for some multi-lock cycles. Incorrect `dieWS()` use in `univ_laog` would be dangerous because WordSet IDs can be recycled.

The IR instrumentation deliberately treats atomics conservatively: CAS is modeled as a read, store-conditionals are ignored, and dynamic linker code is skipped. These choices are performance-oriented but can affect precision.

Shadow-memory lifecycle choices are subtle. Marking munmap/free as no-access controls memory growth and addressability reports, but it is expensive. Copying shadow state during realloc/remap has FIXME notes about whether the full memory state machine should apply.

Client request handling is broad and assertion-heavy. Some impossible pthread-library states are reported as library bugs, while other unexpected conditions still assert. Platform-specific synchronization nesting and thread-creation ignoring add conditional behavior that must remain balanced.

## Test and Build Signals

Build signals include successful compilation with the Valgrind tool interface, VEX IR types, replacement malloc API, platform-specific branches for Linux, Solaris, and FreeBSD, and no host/guest word-size mismatch at runtime. Command-line parsing should accept documented Helgrind options and pass unrecognized malloc options to the replacement malloc parser.

Runtime signals include correct race reports from instrumented reads/writes, no internal assertion failures under `--hg-sanity-flags`, correct pthread misuse reports for bad unlocks, wrong lock kinds, locked destroys, condvar misuse, and barrier misuse, stable lock-order reports when `--track-lockorders=yes`, and bounded `univ_laog` growth under lock churn.

Memory tests should exercise malloc/calloc/realloc/free, heap clean requests, mmap/munmap, stack growth, stack reference filtering, and `--free-is-write`. Thread tests should cover create, exit, join, fork child cleanup, Ada task hooks, ignored thread-creation scopes, and still-held locks at thread exit.

Synchronization tests should cover recursive and non-recursive mutexes, rwlocks in read and write mode, spinlock shims, condvar signal/wait/destroy, sem_init/post/wait/destroy including initial values, barrier init/wait/resize/destroy, and user-defined happens-before annotations. Diagnostics signals include GDB monitor `info locks`, `accesshistory` with full history enabled, xtree memory output, stats output, and optional undestroyed lock reporting.
