# Research: sources/llvm-project/openmp/runtime/src/kmp_runtime.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8a6d58a51041_0001: lines 1-7066
- chunk_459ebe64fd80_0002: lines 7067-9388

## Synthesized Findings

### chunk_8a6d58a51041_0001 lines 1-7066

# Chunk Research: chunk_8a6d58a51041_0001

Source: `sources/llvm-project/openmp/runtime/src/kmp_runtime.cpp`
Line range: 1-7066

## Scope Summary

This chunk covers the first 7066 lines of `kmp_runtime.cpp`, including early includes and globals, global thread-id discovery, warnings/abort/storage-map diagnostics, ordered and single-region support, the main parallel fork/join paths, serialized parallel handling, team/thread/root allocation and reuse, worker-thread launch, runtime shutdown, duplicate library registration, MIC/mwait probing, and the opening of serial runtime initialization.

The chunk is the core lifecycle implementation for OpenMP runtime execution up to, but not including, the full body of `__kmp_do_serial_initialize()` and later APIs in the same file. Later chunks must be consulted for middle/parallel initialization, hidden-helper initialization, task invocation wrappers, public push APIs, internal fork/join barrier implementations, cleanup internals, affinity display helpers, pause/resume, distributed barrier resize helpers, and target initialization.

## APIs And Entry Points

### Thread identity and registration

- `__kmp_get_global_thread_id()` finds the current runtime global thread id. It prefers thread-local mechanisms (`KMP_TDATA_GTID`, keyed TLS) when enabled, otherwise scans `__kmp_threads` by comparing the current stack address against each thread's recorded stack bounds. It refines stack bounds for root threads when the stack grows. The function explicitly documents a known unsynchronized access risk while scanning `__kmp_threads`.
- `__kmp_get_global_thread_id_reg()` returns a valid gtid, registering a new root thread under `__kmp_initz_lock` if the caller has no gtid. It can perform serial initialization via `__kmp_do_serial_initialize()` or register a sibling root via `__kmp_register_root(FALSE)`.
- `__kmp_register_root(int initial_thread)` creates or reuses the root data hierarchy for a root thread, assigns a gtid, updates `__kmp_all_nth`, `__kmp_nth`, gtid mode, root/hot/serial teams, TLS, affinity state, contention group root, OMPT/OMPD notifications, and creates the root worker representation.
- `__kmp_unregister_root_current_thread(int gtid)` and Windows-only `__kmp_unregister_root_other_thread(int gtid)` remove inactive root threads, waiting for proxy or hidden-helper tasks before resetting root state.

### Parallel, serialized parallel, and teams control

- `__kmp_fork_call(...)` is the main parallel-region fork entry. It decides whether execution is serialized, a regular parallel region, a teams construct, or a parallel nested inside teams. It computes thread count from `num_threads`, ICVs, task thread limits, dynamic adjustment, active-level limits, and library mode. It allocates a team, copies/overrides ICVs, handles proc-bind, hot teams, OMPT events, ITT frames, affinity setup, internal fork barrier, and primary-thread microtask invocation.
- `__kmp_join_call(...)` is the matching join entry. It handles serialized regions, regular parallel joins, teams-exit special cases, OMPT/ITT events, affinity restoration, task state restoration, root active/in-parallel accounting, freeing/reusing teams, and restoring the parent team onto the primary thread.
- `__kmp_serialized_parallel(ident_t *loc, kmp_int32 global_tid)` enters a serialized parallel region. It uses the calling thread's cached serial team or allocates a new serial team for nested serialized use, pushes a new implicit task, copies ICVs from the parent, applies nested nthreads and proc-bind ICVs, manages dispatch/task-team stacks, display affinity, cancel state, and OMPT callbacks.
- `__kmp_serial_fork_call(...)` executes serialized fork work for Intel and GNU call contexts. Intel mode invokes the microtask directly, with special handling for teams master and for parent-team argv reuse when `ap == NULL`. GNU mode returns to caller after setting up lightweight OMPT task-team state.
- `__kmp_fork_in_teams(...)` handles a parallel region closely nested inside a teams construct. It can execute serialized nested work directly, or update the already-created hot parent team, adjust team size for `num_threads`, update teams metadata, partition places, perform an internal fork, and invoke the primary microtask.
- `__kmp_is_fork_in_teams()` and `__kmp_is_entering_teams()` encode teams-related fork classification.
- `__kmp_parallel_deo()` and `__kmp_parallel_dxo()` implement ordered parallel-region enter/exit bookkeeping. With `BUILD_PARALLEL_ORDERED`, they wait on and update `team->t.t_ordered.dt.t_value`; with consistency checks they push/pop ordered synchronization state.
- `__kmp_enter_single()` and `__kmp_exit_single()` implement `single` construct arbitration via `team->t.t_construct` and the thread-local `this_construct`, with optional consistency checking and ITT instrumentation.

### ICV and query APIs in this chunk

- `__kmp_save_internal_controls()` pushes an ICV snapshot onto a serialized team's control stack when nested serialized levels require per-level restoration.
- `__kmp_set_num_threads()` clamps and stores `nproc`, and may shrink the root hot team immediately when the runtime is initialized, the root is inactive, hot teams are enabled, and hot-team mode allows releasing extra threads.
- `__kmp_set_max_active_levels()` validates and stores `max_active_levels`.
- `__kmp_get_max_active_levels()` returns the current task ICV value.
- `__kmp_set_num_teams()`, `__kmp_get_max_teams()`, `__kmp_set_teams_thread_limit()`, and `__kmp_get_teams_thread_limit()` manipulate global per-device teams ICVs.
- `__kmp_set_schedule()` validates public schedule kind/chunk, maps public `kmp_sched_t` values to internal `sched_type`, applies modifiers, and stores the current task schedule ICV.
- `__kmp_get_schedule()` maps the internal schedule ICV back to public kind and chunk.
- `__kmp_get_ancestor_thread_num()` and `__kmp_get_team_size()` answer nesting queries, including special adjustment for teams constructs where multiple nested teams share an apparent level.
- `__kmp_get_schedule_global()` synthesizes a runtime schedule from global schedule kind, chunk, static flavor, guided flavor, and modifiers.

### Team, thread, and root lifecycle

- `__kmp_reserve_threads()` computes the usable thread count for a fork while `__kmp_forkjoin_lock` is held. It applies dynamic adjustment, `KMP_ALL_THREADS`/device thread limit, `OMP_THREAD_LIMIT` via contention-group accounting, hidden-helper reserved slots, array-capacity expansion, warnings, and strict `num_threads` errors.
- `__kmp_fork_team_threads()` installs the primary thread and workers into a team, optionally using an existing hot team. It initializes per-thread team cache fields, barrier states, teams metadata, distributed barriers, task state, and display-affinity flags.
- `__kmp_allocate_team()` is the main team allocator/reuser. It prefers hot teams when appropriate, then team pool entries, then fresh allocation. It handles hot-team same-size reuse, shrink, growth, reserved workers, team-array reallocation, barrier resizing, place partitioning, OMPT ids, task-team slots, argv allocation, and initial barrier state.
- `__kmp_free_team()` returns non-hot teams to the team pool after waiting for reap-safe workers, releasing task teams, freeing nested nthreads overrides, freeing worker threads, and handling distributed barrier removal. For hot teams it keeps the structure and may pop contention-group roots from worker threads created for teams constructs.
- `__kmp_reap_team()` destroys a pooled team's arrays, argv storage, and team object.
- `__kmp_allocate_thread()` gets a worker from `__kmp_thread_pool` or creates a new OS worker. It initializes monitor thread creation if required, assigns a gtid (respecting hidden-helper slots), allocates a reserve serial team, initializes thread state, random state, barrier flags, affinity state, counters, TLS mode, and calls `__kmp_create_worker()`.
- `__kmp_free_thread()` does not destroy the worker; it clears team/root/dispatch associations, switches barrier flags to thread-local waiting, releases contention-group state, frees implicit task state, inserts the thread into the sorted thread pool by gtid, updates pool-active accounting, and decrements `__kmp_nth`.
- `__kmp_reap_thread()` terminates and destroys a worker/root thread object. For non-root workers it releases the fork barrier, calls `__kmp_reap_worker()`, then frees implicit tasks, fast memory, suspend state, consistency stack, private common table, bget data, affinity mask, hierarchical scheduling data, serial team, and the `kmp_info_t`.
- `__kmp_expand_threads()` grows `__kmp_threads` and `__kmp_root`, preserving old arrays in `__kmp_old_threads_list` for readers and resizing the threadprivate cache when needed.
- `__kmp_initialize_root()` allocates and initializes a root team and initial hot team for a root hierarchy.
- `__kmp_initialize_info()` initializes a `kmp_info_t` for membership in a given team: team cache, tid, reap state, root pointer, implicit task, dispatch buffer, private common table, contention group, and dispatch indexes.
- `__kmp_initialize_team()` and `__kmp_reinitialize_team()` set team-level fields and implicit-task ICVs for new or reused teams.
- `__kmp_allocate_team_arrays()`, `__kmp_free_team_arrays()`, and `__kmp_reallocate_team_arrays()` manage arrays for team threads, shared dispatch buffers, per-thread dispatch, and implicit-task taskdata.
- `__kmp_alloc_argv_entries()` manages inline versus page-allocated argv storage for microtask arguments.
- `__kmp_free_hot_teams()` and `__kmp_reset_root()` recursively free hot-team trees and root hierarchy state on root unregister.

### Worker loop and shutdown

- `__kmp_launch_thread(kmp_info_t *this_thr)` is the worker OS-thread body. It initializes profiling/OMPT/OMPD/consistency state, waits at `__kmp_fork_barrier()`, runs assigned team microtasks through `team->t.t_invoke(gtid)`, joins through `__kmp_join_barrier()`, exits when `g_done` is set, runs threadprivate destructors, finalizes profiling, and returns its thread object.
- `__kmp_internal_end_dest()` is a TLS destructor adapter that decodes stored `gtid + 1` and calls `__kmp_internal_end_thread()`.
- `__kmp_internal_end_dtor()` is a Unix dynamic-library destructor that calls the atexit shutdown path.
- `__kmp_internal_end_atexit()` calls `__kmp_internal_end_library(-1)` and closes the Windows console.
- `__kmp_internal_end()` unregisters this runtime instance, marks `g_done`, reaps monitor/workers/teams/task teams as appropriate, waits for Unix blocking workers, clears `__kmp_init_common` and `__kmp_init_gtid`, calls `__kmp_cleanup()`, and finalizes OMPT.
- `__kmp_internal_end_library(int gtid_req)` performs full-library shutdown, including hidden-helper team deinit, root unregister for the calling root, worker early return, locking on `__kmp_initz_lock` and `__kmp_forkjoin_lock`, `__kmp_internal_end()`, allocator finalization, and Windows console cleanup.
- `__kmp_internal_end_thread(int gtid_req)` handles thread-exit cleanup. It may unregister a root, skip dynamic-library global shutdown unless hard-paused, and only calls `__kmp_internal_end()` when no root siblings remain.
- `__kmp_itthash_clean()` frees ITT region/barrier domain hash entries during shutdown.

### Diagnostics, registration, and platform helpers

- `__kmp_check_stack_overlap()`, `__kmp_print_storage_map_gtid()`, `__kmp_print_thread_storage_map()`, and `__kmp_print_team_storage_map()` implement storage-map diagnostics and stack-overlap validation.
- `__kmp_warn()`, `__kmp_abort_process()`, `__kmp_abort_thread()`, and `__kmp_infinite_loop()` implement warning and abort behavior.
- Windows `DllMain()` calls library/thread cleanup on detach when safe.
- `__kmp_get_random()` and `__kmp_init_random()` implement the per-thread linear congruential random generator used by dynamic random thread adjustment.
- Debug-only `__kmp_print_structure()` and helpers dump global thread/root/team/pool relationships.
- `__kmp_register_library_startup()` detects duplicate OpenMP runtime copies using an environment variable, shared memory, or `/tmp` file depending on platform support. It checks whether a neighboring runtime is alive by parsing an encoded flag address/value, honors `KMP_DUPLICATE_LIB_OK`, and removes dead registrations.
- `__kmp_unregister_library()` removes the registration if it belongs to this runtime instance.
- MIC and mwait helpers in this chunk include `__kmp_check_mic_type()` and `__kmp_user_level_mwait_init()`, plus a weak fallback `getauxval()` when needed.
- `__kmp_do_serial_initialize()` begins at line 7053 but this chunk only includes its assertions and `ompt_pre_init()` call through line 7066.

## Control Flow

### Normal first-use path

If a thread enters the runtime without a gtid, `__kmp_get_global_thread_id_reg()` obtains `__kmp_initz_lock` and either performs serial initialization or calls `__kmp_register_root(FALSE)`. Root registration obtains `__kmp_forkjoin_lock`, ensures global arrays have capacity, picks a gtid slot, updates global counters and gtid mode, initializes root/hot/serial teams, installs the root thread into `__kmp_threads`, sets TLS, creates worker state for the root, initializes barrier and affinity bookkeeping, creates a contention-group root, sends tool callbacks, and releases the forkjoin lock.

The actual serial initialization body is outside this chunk after line 7066, but this chunk shows the bootstrap functions it depends on and the start of `__kmp_do_serial_initialize()`.

### Regular parallel fork and join

`__kmp_fork_call()` initializes parallel runtime state if needed, reads the caller's current team/root/task ICVs, emits OMPT parallel-begin callbacks, and classifies teams-related cases. For non-serialized execution it acquires `__kmp_forkjoin_lock` while reserving threads and allocating a team. It sets team parent, master tid, current construct count, microtask, invoker, level/active-level, schedule, cancellation state, allocator, nested-nthreads state, floating-point control, argv, root active state, and worker memberships. It then releases the forkjoin lock after `__kmp_fork_team_threads()` and ICV-copy setup. If not a teams outer fork, `__kmp_internal_fork()` wakes workers. The primary thread invokes `team->t.t_invoke(gtid)`.

`__kmp_join_call()` reverses the process. It performs the internal join barrier unless exiting an internal teams path, sends tool callbacks, restores affinity partitions, handles the special hot-team-preserving path for parallel regions inside teams, otherwise locks `__kmp_forkjoin_lock`, decrements root parallel accounting, ends implicit tasks, restores the parent task/team state, frees or parks the team, restores primary-thread cache fields, and returns control to serial execution.

### Serialized parallel path

When thread limits, nesting limits, serial-library mode, or dynamic adjustment reduce execution to one thread, `__kmp_fork_call()` calls `__kmp_serial_fork_call()`, which calls `__kmpc_serialized_parallel()`. The serialized team becomes the current team, nested serialization level is incremented, a new implicit task and dispatch stack frame are set up, ICVs are copied and adjusted, and OMPT events are emitted. Intel call context directly invokes the microtask. GNU call context returns to caller with lightweight OMPT state linked. `__kmp_join_call()` detects `team->t.t_serialized` and delegates exit to `__kmpc_end_serialized_parallel()` with teams-level adjustments.

### Team and thread reuse

Team allocation prefers hot teams when the root is inactive or when a suitable nested hot team exists. Hot-team reuse is optimized to avoid unnecessary writes; same-size reuse mostly reinitializes task/ICV state, shrink paths either free extra threads or park them depending on hot-team mode, and grow paths revive reserved threads, reallocate arrays, or allocate new workers. Non-hot teams are pulled from `__kmp_team_pool` if large enough; undersized pooled teams are reaped. Fresh teams allocate all team arrays and argv storage.

Worker allocation prefers `__kmp_thread_pool`, removing a sorted-by-gtid entry, clearing pool-active state, and reinitializing it for the target team. If no worker is available, a new `kmp_info_t` is allocated, assigned a gtid, given a reserve serial team, initialized, added to counters, assigned affinity state, and created as an OS worker.

Worker freeing clears runtime associations and inserts the thread into the sorted pool. Reaping is deferred until shutdown or root reset.

### Shutdown flow

Shutdown has separate thread-exit and library-exit APIs. Both protect global teardown with `__kmp_initz_lock` and `__kmp_forkjoin_lock` after early checks. Hidden-helper team shutdown is requested before broader teardown when initialized. Root threads unregister themselves if inactive; active root shutdown sets abort/done and returns. Worker threads generally just clear task-team state and return. Full teardown unregisters the duplicate-library marker, sets `g_done`, reaps worker pool and team pool when no active roots remain, reaps monitor as needed, waits for Unix blocking workers, clears init flags, calls cleanup, and finalizes OMPT.

## State And Data Structures

Major global state touched in this chunk:

- `__kmp_threads`, `__kmp_root`, `__kmp_threads_capacity`, `__kmp_old_threads_list`: global thread/root registries and capacity-management state.
- `__kmp_nth`, `__kmp_all_nth`, `__kmp_max_nth`, `__kmp_sys_max_nth`, `__kmp_avail_proc`: live/allocated/capacity accounting.
- `__kmp_thread_pool`, `__kmp_thread_pool_insert_pt`, `__kmp_thread_pool_active_nth`: sorted worker reuse pool and active-pool accounting.
- `__kmp_team_pool`: reusable non-hot team pool.
- `__kmp_global.g.g_done`, `__kmp_global.g.g_abort`, `__kmp_global.g.g_dynamic_mode`: shutdown and dynamic-thread policy.
- `__kmp_init_serial`, `__kmp_init_parallel`, `__kmp_init_gtid`, `__kmp_init_common`, `__kmp_init_monitor`, hidden-helper init flags: runtime initialization flags.
- `__kmp_forkjoin_lock`, `__kmp_initz_lock`, `__kmp_monitor_lock`, `__kmp_tp_cached_lock`, `__kmp_stdio_lock`, `__kmp_exit_lock`: bootstrap locks protecting critical lifecycle paths.
- `__kmp_nested_nth`, `__kmp_nested_proc_bind`, `__kmp_sched`, `__kmp_chunk`, `__kmp_static`, `__kmp_guided`, `__kmp_nteams`, `__kmp_teams_thread_limit`: ICV and schedule globals.
- Hot-team settings `__kmp_hot_teams_max_level` and `__kmp_hot_teams_mode`.
- Affinity globals under `KMP_AFFINITY_SUPPORTED`, including `__kmp_affinity`, display-affinity flags, and place partitions.
- Tooling/profiling state for OMPT, OMPD, ITT, and LLVM time tracing.
- Duplicate-library registration globals `__kmp_registration_flag`, `__kmp_registration_str`, and, when shared-memory registration is enabled, `__kmp_shm_available`, `__kmp_tmp_available`, and `temp_reg_status_file_name`.

Major object fields manipulated:

- `kmp_info_t::th`: team/root pointers, current task, serial team, dispatch pointer, local construct counter, task state, reap state, pool links, suspend/sleep state, barrier slots, hot-team array, teams metadata, place partition, default allocator, contention-group root, random generator, consistency stack, private common table.
- `kmp_team_t::t`: thread arrays, dispatch arrays, implicit-task data, argv, parent, level/active level, serialized count, nproc/max_nproc, microtask/invoker, master metadata, task-team pointers, nested nthreads pointer, proc-bind, schedule, cancel state, barrier state, distributed barrier pointer, hot-team size-changed flag, default allocator, OMPT info.
- `kmp_root_t::r`: root team, hot team, root thread, active flag, in-parallel count, begin lock/state, blocktime, affinity assignment flag.
- `kmp_cg_root_t`: contention-group root, thread limit, nthreads, parent group link.

## Dependencies

Headers included at the top provide most types and helpers: `kmp.h`, affinity, atomics, environment, errors/i18n/io, ITT, settings, stats, string helpers, wait/release, dispatch, utils, optional hierarchical dispatch, OMPT, OMPD, and LLVM time profiler.

Important external or later-defined functions/macros visible in this chunk include:

- Initialization and cleanup: `__kmp_parallel_initialize()`, `__kmp_serial_initialize()` indirectly, `__kmp_cleanup()`, `ompt_pre_init()`, `ompt_fini()`, `__kmp_init_memkind()`, `__kmp_init_target_mem()`, `__kmp_fini_*`, `__kmp_init_target_task()`.
- Thread and OS operations: `__kmp_create_worker()`, `__kmp_reap_worker()`, `__kmp_create_monitor()`, `__kmp_reap_monitor()`, `__kmp_still_running()`, `__kmp_is_thread_alive()`, `__kmp_free_handle()`, TLS get/set helpers.
- Barrier and synchronization: `__kmp_fork_barrier()`, `__kmp_join_barrier()`, `__kmp_internal_fork()`, `__kmp_internal_join()`, `__kmp_resize_dist_barrier()`, `__kmp_add_threads_to_team()`, `distributedBarrier`.
- Tasking: `__kmp_init_implicit_task()`, `__kmp_push_current_task_to_thread()`, `__kmp_pop_current_task_from_thread()`, `__kmp_free_implicit_task()`, `__kmp_push_task_team_node()`, `__kmp_free_task_team()`, `__kmp_reap_task_teams()`, `__kmp_wait_to_unref_task_teams()`, `__kmp_task_team_wait()`.
- ICV helpers: `copy_icvs()`, `set__nproc()`, `get__nproc_2()`, `get__dynamic_2()`, `set__max_active_levels()`, `get__sched_2()`, schedule modifier helpers and mapping table.
- Affinity and topology: `__kmp_assign_root_init_mask()`, `__kmp_reset_root_init_mask()`, `__kmp_affinity_set_init_mask()`, `__kmp_aux_display_affinity()`, `kmp_affinity_raii_t`.
- Tooling: many OMPT callback helpers, OMPD breakpoints, ITT frame/metadata/stack helpers, stats macros.
- Environment/registration: `__kmp_env_get/set/unset`, `__kmp_detect_shm()`, `__kmp_detect_tmp()`, `__kmp_is_address_mapped()`, shared-memory and POSIX file APIs under `KMP_USE_SHM`.

## Risks And Edge Cases

- `__kmp_get_global_thread_id()` explicitly contains an unsynchronized scan over `__kmp_threads`; comments describe a use-after-free style race if a thread unregisters while another thread scans.
- `__kmp_fork_call()` comments note potentially unsafe assumptions around `__kmp_init_serial` and `__kmp_threads` not being synchronized with shutdown.
- Many lifecycle functions rely on strict lock ordering: registration and shutdown use `__kmp_initz_lock` and `__kmp_forkjoin_lock`; comments warn that unregister paths should not be called while holding conflicting locks.
- `__kmp_expand_threads()` relies on callers holding `__kmp_forkjoin_lock` and keeps old thread arrays alive to avoid invalidating concurrent readers. Cleanup of old arrays is outside this chunk.
- Capacity accounting must subtract reserved hidden-helper slots except while initializing hidden-helper threads. Incorrect accounting could overlap helper and regular gtid slots.
- Hot-team handling has complex level arithmetic for teams constructs. Several paths intentionally avoid changing apparent nesting levels or preserve hot teams for reuse; cross-path consistency depends on matching fork/join teams logic.
- Distributed-barrier paths require `th_used_in_team` state transitions and explicit wakeups. Incorrect ordering can leave workers waiting on old barrier locations.
- Tasking cleanup waits for `KMP_SAFE_TO_REAP`, may resume sleeping threads, and has Windows-specific dead-thread handling. A worker stuck in tasking can stall team free.
- `__kmp_free_thread()` frees implicit task state before pooling because implicit task data can be shared in some hot-team-disabled cases. Future changes around implicit task ownership must preserve this invariant.
- `__kmp_reap_thread()` notes a timing hole around `th_active_in_pool` and `__kmp_thread_pool_active_nth` if a worker is killed while waking; comments treat this as harmless during unload.
- Duplicate-library detection dereferences an address parsed from another registration after checking it is mapped. This remains inherently platform-sensitive and depends on `__kmp_is_address_mapped()`.
- Shared-memory registration uses fixed `SHM_SIZE` and falls back to `/tmp` or env vars. `/tmp` selection ignores `TMPDIR` by TODO, and failure modes rely on warning plus fallback.
- `__kmp_unregister_library()` frees `temp_reg_status_file_name` but does not set it to null in this chunk; repeated unregister attempts are guarded by registration state but could be fragile if called out of expected order.
- Serialized parallel regions allocate nested dispatch buffers and sometimes new serial teams. Comments acknowledge resource exhaustion concerns and questions about ICV behavior for nested serialized teams.
- FP control propagation only exists on x86/x86_64. Other architectures use no-op macros.
- `__kmp_launch_thread()` has a consistency-stack allocation comment marked as possible memory leak; the matching free is in `__kmp_reap_thread()` if consistency checking is enabled.
- `__kmp_do_serial_initialize()` begins at the chunk boundary; initialization side effects after `ompt_pre_init()` are not visible here.

## Unresolved Cross-Chunk References

- Full serial initialization: `__kmp_do_serial_initialize()` starts at lines 7053-7066 and continues beyond this chunk. Its allocation of global arrays, settings parsing, library registration startup invocation, and initial root registration must be researched in the next chunk.
- Middle and parallel initialization: `__kmp_parallel_initialize()`, `__kmp_middle_initialize()`, hidden-helper initialization, and target initialization are declared or called here but defined later.
- Internal barriers: `__kmp_internal_fork()`, `__kmp_internal_join()`, `__kmp_fork_barrier()`, and `__kmp_join_barrier()` are central to worker wake/join behavior but are only referenced in this chunk.
- Serialized parallel exit: `__kmpc_end_serialized_parallel()` is called but not defined here; it must restore serialized-team state, dispatch stack, task-team stack, and ICV stack created in this chunk.
- Tasking internals: task-team wait/free/reap, implicit task initialization/free, current-task push/pop, and proxy or hidden-helper task handling are cross-file or later-chunk dependencies.
- Cleanup internals: `__kmp_cleanup()` is declared and called but implemented later; it likely frees global arrays, old thread lists, settings, locks, and other state touched here.
- Affinity display and reset helpers, distributed-barrier resizing helpers, pause/resume helpers, and target-task initialization are only referenced here and need later chunks for complete behavior.
- OMPT/OMPD and ITT helpers are mostly external or included through support-specific headers; event ordering is visible here but callback data structure details are not.


### chunk_459ebe64fd80_0002 lines 7067-9388

# Chunk Research: chunk_459ebe64fd80_0002

Source path: `sources/llvm-project/openmp/runtime/src/kmp_runtime.cpp`
Line range: 7067-9388

## Scope

This chunk is the closing slice of `kmp_runtime.cpp`. It starts inside `__kmp_do_serial_initialize()` after earlier OMPT pre-initialization and covers the rest of the file through staged runtime initialization, invoked-task entry/exit, teams-region support, fork/join barriers, optional load balancing, shutdown cleanup, user-facing runtime control helpers, affinity-format capture, blocktime/default settings, reduction-method selection, pause/resume, distributed-barrier resizing, hidden-helper thread initialization, nesting-mode setup, libomptarget callback lookup, and disabled-feature export stubs.

The range is executable runtime code, not a standalone compilation unit. It depends heavily on file-scope declarations and initialization prologue code from earlier chunks, plus OpenMP runtime data structures and platform feature macros from surrounding headers.

## APIs And Data Defined

- Initialization APIs:
  - `__kmp_serial_initialize()` wraps `__kmp_do_serial_initialize()` with `__kmp_initz_lock`.
  - `__kmp_middle_initialize()` wraps `__kmp_do_middle_initialize()` with the same bootstrap lock.
  - `__kmp_parallel_initialize()` performs parallel-stage setup after serial/middle initialization.
  - `__kmp_hidden_helper_initialize()` initializes hidden-helper affinity, counters, and helper teams after parallel initialization.
  - The visible tail of `__kmp_do_serial_initialize()` initializes locks, allocator, runtime configuration defaults, barriers, environment, thread/root arrays, root thread registration, atfork/atexit/signal hooks, version/environment output, and OMPT post-init.
  - `__kmp_do_middle_initialize()` finalizes affinity/topology-derived defaults, default team size, nesting-mode thread counts, blocktime adjustment, and `__kmp_init_middle`.

- Task invocation and teams APIs:
  - `__kmp_run_before_invoked_task()` resets per-thread construct and dispatch state and pushes consistency-check parallel state.
  - `__kmp_run_after_invoked_task()` pops consistency state and finishes the implicit task.
  - `__kmp_invoke_task_func()` runs a regular team microtask with ITT, OMPT, SSC, and stats instrumentation.
  - `__kmp_teams_master()` creates a contention-group root for a teams primary thread, forks the league's wrapped microtask, adjusts recorded team size, and joins without a worker join barrier.
  - `__kmp_invoke_teams_master()` is the invoked-task wrapper for the outer teams league and marks OMPT parallel flags as `ompt_parallel_league`.

- Runtime ICV/control APIs:
  - `__kmp_push_num_threads()` and `__kmp_push_num_threads_list()` record requested `num_threads` values on the current thread.
  - `__kmp_set_strict_num_threads()` records strict `num_threads` diagnostics metadata.
  - `__kmp_push_num_teams()` and `__kmp_push_num_teams_51()` compute and store requested teams/threads limits for OpenMP 5.0 and 5.1 style bounds.
  - `__kmp_push_proc_bind()` records the next `proc_bind` setting.
  - `__kmp_user_set_library()` and `__kmp_aux_set_library()` set serial/turnaround/throughput library behavior.
  - `__kmp_aux_set_stacksize()` sets the default worker stack size before parallel initialization.
  - `__kmp_aux_set_blocktime()` normalizes and stores blocktime and monitor intervals in the current and serial teams.
  - `__kmp_aux_set_defaults()` re-runs environment parsing from a caller-provided string.
  - `__kmp_omp_display_env()` initializes as needed and prints the OpenMP environment.

- Fork/join and load-balancing APIs:
  - `__kmp_internal_fork()` resets team construct/ordered/dispatch state and releases workers through the fork barrier.
  - `__kmp_internal_join()` waits at the join barrier and emits OMPT barrier/implicit-task end callbacks.
  - Under `USE_LOAD_BALANCE`, `__kmp_active_hot_team_nproc()` counts active hot-team workers and `__kmp_load_balance_nproc()` computes a dynamic team size from system load, hot-team activity, and pool activity.

- Cleanup and begin/end helpers:
  - `__kmp_cleanup()` tears down parallel, middle, and serial runtime state, frees thread/root arrays, old thread-array copies, locks, OMPD environment memory, affinity strings, nesting arrays, stats, and the default allocator.
  - `__kmp_ignore_mppbeg()` and `__kmp_ignore_mppend()` read legacy environment variables that can make `__kmpc_begin()`/`__kmpc_end()` non-no-op.
  - `__kmp_internal_begin()` registers/looks up the current root and sets `r_begin` under `r_begin_lock`.

- Team-query and affinity-format APIs:
  - Static `__kmp_aux_get_team_info()` resolves the teams team associated with the current thread, accounting for serialized nesting.
  - `__kmp_aux_get_team_num()` and `__kmp_aux_get_num_teams()` implement team-number queries with serialized-teams fallbacks.
  - `kmp_affinity_format_field_t` and `__kmp_affinity_format_table[]` define supported affinity-format fields.
  - `__kmp_aux_capture_affinity_field()` parses one `%` field, formats thread/team/process/host/affinity data, and advances the parser.
  - `__kmp_aux_capture_affinity()` formats a complete affinity string into a `kmp_str_buf_t`.
  - `__kmp_aux_display_affinity()` prints the captured string.

- Reduction and pause APIs:
  - `__kmp_determine_reduction_method()` selects critical, atomic, tree, or empty reduction paths based on team size, compiler-generated support, architecture/OS tuning, and `KMP_FORCE_REDUCTION`.
  - `__kmp_get_reduce_method()` exposes the current thread's packed reduction method for tests.
  - `__kmp_soft_pause()`, `__kmp_hard_pause()`, `__kmp_resume_if_soft_paused()`, and `__kmp_pause_resource()` implement pause-resource state transitions.

- Barrier resizing and hidden-helper APIs/data:
  - `__kmp_resize_dist_barrier()` removes workers from a distributed-barrier team, wakes sleeping workers as needed, updates the barrier thread count, and resets the release state.
  - `__kmp_add_threads_to_team()` marks workers for re-entry into the team and waits until they report `th_used_in_team == 1`.
  - Global hidden-helper state is defined: `__kmp_hidden_helper_threads`, `__kmp_hidden_helper_main_thread`, `__kmp_unexecuted_hidden_helper_tasks`, `__kmp_hidden_helper_threads_num`, and `__kmp_enable_hidden_helper`.
  - Anonymous-namespace `__kmp_hit_hidden_helper_threads_num` and `__kmp_hidden_helper_wrapper_fn()` synchronize hidden-helper thread startup.
  - `__kmp_hidden_helper_threads_initz_routine()` registers a hidden-helper root, records helper-thread pointers, launches a helper fork, clears initialization state, and releases deinitialization waiters.

- Nesting/libomptarget/export APIs:
  - `__kmp_init_nesting_mode()` allocates nesting-mode arrays and ensures `__kmp_nested_nth` capacity.
  - `__kmp_set_nesting_mode_threads()` derives nested team sizes from topology or a fallback heuristic and updates `nproc`/`max_active_levels`.
  - When `ENABLE_LIBOMPTARGET` is set, `kmp_target_sync_cb` and `__kmp_target_init()` dynamically resolve `__tgt_target_sync`.
  - Disabled-feature stubs export `__kmp_reset_stats()`, `__kmp_omp_debug_struct_info`, `__kmp_debugging`, `__kmp_itt_fini_ittlib()`, and `__kmp_itt_init_ittlib()` when corresponding features are off.

## Control Flow

Initialization is staged and lock-protected. Public wrappers first check the relevant flag, acquire `__kmp_initz_lock`, re-check, then call the internal initializer. Serial initialization creates global locks and arrays, registers the initial root, and marks `__kmp_init_serial`; middle initialization depends on serial state and computes topology/affinity-sensitive defaults before setting `__kmp_init_middle`; parallel initialization depends on middle state, rejects initialization while `g_done` is set, saves x86 floating-point control state where applicable, initializes suspend support, chooses the dynamic mode, and marks `__kmp_init_parallel`.

Hidden-helper initialization is deliberately sequenced after parallel initialization. It first calls `__kmp_parallel_initialize()` without holding `__kmp_initz_lock`, then acquires the lock for the hidden-helper double-check to avoid deadlock. The platform-independent helper-thread setup is delegated to `__kmp_do_initialize_hidden_helper_threads()`, with synchronization through hidden-helper wait/release functions outside this chunk.

The regular invoked-task path is: reset dispatch/construct state, enter optional ITT/OMPT/stats instrumentation, call `__kmp_invoke_microtask()` using the team's stored microtask pointer and argument vector, clear OMPT exit-frame state, leave instrumentation, then finish the implicit task. The teams variant wraps `__kmp_teams_master()`, which creates a new contention-group root and launches the wrapped teams microtask using `__kmp_fork_call()`.

The fork path resets team-level construct, ordered, and dispatch-buffer state, validates team membership in debug builds, and releases workers through `__kmp_fork_barrier()`. The join path waits through `__kmp_join_barrier()` and then emits OMPT sync-region and implicit-task-end callbacks depending on the waiting state and whether the parallel region represents teams or a normal implicit parallel barrier.

Teams sizing flows through `__kmp_push_num_teams()` or `__kmp_push_num_teams_51()`, then into static `__kmp_push_thread_limit()`. That helper initializes middle state if necessary, computes defaults from `__kmp_teams_thread_limit`, `__kmp_avail_proc`, `__kmp_dflt_team_nth`, task `thread_limit`, and `__kmp_teams_max_nth`, emits warnings for impossible user requests, and stores the effective per-team thread count in `th_teams_size.nth`.

Cleanup runs in reverse-stage order: remove signals and clear parallel state, uninitialize affinity/hierarchy and clear middle state, destroy the runtime and clear serial state, then free threadprivate caches, root/thread arrays, old thread arrays, lock tables, OMPD data, affinity/nesting allocations, hierarchical schedulers, stats, and allocator state. This function assumes its caller already holds the initialization lock.

Affinity formatting is a small parser loop. `__kmp_aux_capture_affinity()` iterates literals and `%` fields; each field parser handles `%%`, zero-padding, justification, up to eight width digits, short or `{long}` field names, then dispatches on canonical short name to collect current thread, team, host, process, native-thread, ancestor, teams, or affinity-mask data.

Reduction-method selection first uses the team size to choose `empty_reduce_block` for serialized teams. For larger teams it tests whether compiler-generated atomic and tree reductions are available, applies architecture/OS-specific heuristics, and finally lets `__kmp_force_reduction_method` override if the forced method is supported.

Pause-resource flow is state-machine based. Soft pause only sets `__kmp_pause_status`; hard pause sets the status and shuts down the runtime via `__kmp_internal_end_thread(-1)`. Soft resume wakes or prevents sleeping workers by checking fork-join barrier flags and suspend locks. The public `__kmp_pause_resource()` validates requested transitions and returns `0` on success or `1` on invalid/already-paused/already-resumed requests.

Distributed-barrier resizing uses `th_used_in_team` as a transition protocol. Removing threads waits for state `3` to become in-use state `1`, stores state `2`, releases the barrier, wakes sleepers until workers report state `0`, then changes the barrier's thread count. Adding threads compare-and-stores `0 -> 3`, wakes them, and spins until each reports state `1`.

## State And Data Effects

- Global runtime lifecycle flags mutated here include `__kmp_global.g.g_abort`, `__kmp_global.g.g_done`, `__kmp_init_serial`, `__kmp_init_middle`, `__kmp_init_parallel`, `__kmp_init_hidden_helper_threads`, `__kmp_init_hidden_helper`, `__kmp_init_counter`, and `__kmp_pause_status`.
- Global configuration/default state initialized or changed here includes `__kmp_dflt_team_nth`, `__kmp_dflt_team_nth_ub`, `__kmp_max_nth`, `__kmp_cg_max_nth`, `__kmp_teams_max_nth`, `__kmp_dflt_blocktime`, `__kmp_monitor_wakeups`, `__kmp_bt_intervals`, `__kmp_library`, `__kmp_static`, barrier branch/pattern arrays, `__kmp_env_checks`, `__kmp_foreign_tp`, dynamic-mode fields, `__kmp_threads_capacity`, `__kmp_tp_capacity`, `__kmp_thread_pool`, `__kmp_team_pool`, `__kmp_threads`, `__kmp_root`, `__kmp_all_nth`, and `__kmp_nth`.
- Per-thread state modified here includes dispatch counters, construct tracking, current ICVs via `set__nproc`, requested next-team settings (`th_set_nproc`, `th_set_nested_nth`, `th_set_proc_bind`), strict num-thread diagnostics, teams metadata, contention-group roots, OMPT thread state/flags/task data, blocktime ICVs, and `th_used_in_team`.
- Per-team state modified here includes construct/ordered state, dispatch-buffer indices, `t_serialized`-related query interpretation, task-team/implicit-task OMPT data, stack stitching IDs through ITT calls, distributed barrier size, and hidden-helper team pointers.
- Heap allocations in this chunk include the serial initialization thread/root block, nesting-mode arrays, nested `num_threads` list copies, teams contention-group roots, old-thread-list cleanup nodes freed during shutdown, and string-buffer scratch storage.
- External/hardware/tool-facing state includes OMPT callback emission, ITT stack-caller enter/leave, signal handler installation/removal, atfork/atexit registration, libomptarget callback lookup, environment-variable parsing/printing, and optional stats/load-balance state.

## Dependencies

- Data structures and macros come from OpenMP runtime headers included earlier in `kmp_runtime.cpp`, including `kmp_info_t`, `kmp_team_t`, `kmp_root_t`, `kmp_task_team_t`, `kmp_disp_t`, `kmp_str_buf_t`, `ident_t`, `ompt_data_t`, `kmp_flag_*`, `KMP_*` atomics/barriers/asserts/tracing, and feature macros such as `OMPT_SUPPORT`, `KMP_AFFINITY_SUPPORTED`, `KMP_USE_MONITOR`, `USE_LOAD_BALANCE`, `ENABLE_LIBOMPTARGET`, and `KMP_STATS_ENABLED`.
- Initialization depends on earlier/later runtime helpers outside this range: `ompt_pre_init()`, `ompd_init()`, `__kmp_validate_locks()`, `__kmp_init_omptarget()`, `__kmp_init_allocator()`, `__kmp_register_library_startup()`, `__kmp_runtime_initialize()`, `__kmp_env_initialize()`, `__kmp_register_root()`, `__kmp_common_initialize()`, `__kmp_register_atfork()`, `__kmp_internal_end_atexit()`, `__kmp_install_signals()`, `ompt_post_init()`, `__kmp_assign_root_init_mask()`, and `__kmp_resume_if_hard_paused()`.
- Fork/join and invocation depend on `__kmp_fork_call()`, `__kmp_join_call()`, `__kmp_fork_barrier()`, `__kmp_join_barrier()`, `__kmp_invoke_microtask()`, `__kmp_finish_implicit_task()`, `__kmp_push_parallel()`, `__kmp_pop_parallel()`, task-team helpers, and OMPT/ITT callback infrastructure defined elsewhere.
- Teams sizing depends on global policy variables such as `__kmp_nteams`, `__kmp_teams_thread_limit`, `__kmp_teams_max_nth`, `__kmp_reserve_warn`, task ICVs, and warning/fatal message catalog support.
- Cleanup depends on shutdown callers from earlier chunks, especially `__kmp_internal_end()`, `__kmp_internal_end_library()`, and `__kmp_internal_end_thread()`, plus allocator, lock, threadprivate, affinity, hierarchy, i18n, stats, and OMPD cleanup helpers.
- Affinity formatting depends on topology/team query helpers, `__kmp_get_ancestor_thread_num()`, `__kmp_expand_host_name()`, `getpid()`, `__kmp_gettid()`, affinity mask stringification, and `kmp_str_buf_t` APIs.
- Reduction selection depends on compiler lowering conventions for atomic/tree reduction metadata, `__kmp_get_team_num_threads()`, `__kmp_force_reduction_method`, packed reduction constants, and build-time architecture/OS macros.
- Hidden-helper code depends on helper synchronization functions, `__kmpc_master()`, `__kmpc_fork_call()`, root registration, and hidden-helper task consumers elsewhere in the OpenMP tasking runtime.

## Risks And Invariants

- Initialization order is a central invariant. Serial state must exist before middle state; middle state must exist before parallel state; hidden-helper state must be initialized only after parallel state. Taking `__kmp_initz_lock` in the wrong order can deadlock, and the hidden-helper code explicitly documents one such ordering hazard.
- `__kmp_do_serial_initialize()` is only partially visible in this chunk. Any reasoning about its locals (`i`, `size`, `gtid`) or preconditions requires the preceding chunk.
- Reinitialization is only partially supported. Serial initialization logs a TODO when `g_done` is set, while parallel initialization spins forever if initialization is attempted during shutdown. Cleanup deliberately nulls pools even if prior shutdown leaked memory.
- Thread/root array allocation and cleanup rely on `__kmp_threads` and `__kmp_root` sharing a single allocated block. Freeing `__kmp_root` separately would be incorrect.
- Lock-protected double-checks guard serial/middle/parallel/hidden-helper initialization. Changing non-atomic reads/writes or removing `TCR_4`/`TCW_SYNC_4` style accesses risks races between sibling root threads.
- Teams sizing must keep `num_teams * num_threads` within `__kmp_teams_max_nth` and must keep at least one thread per team. User-facing warnings are intentionally rate-limited by `__kmp_reserve_warn`.
- The teams path depends on special join behavior: `__kmp_teams_master()` calls `__kmp_join_call(..., 1)` to skip a join barrier because workers remain parked in a fork barrier for inner parallel regions.
- OMPT state transitions are delicate. The code distinguishes teams barriers from implicit parallel barriers and emits callbacks only for specific states and thread roles. Misclassifying `parallel_flags` can produce incorrect tool traces.
- `__kmp_aux_capture_affinity_field()` constructs a `snprintf` format string in a fixed 20-byte buffer and intentionally truncates width parsing to eight digits. Parser pointer advancement for invalid long names is part of the API behavior.
- `__kmp_determine_reduction_method()` contains architecture/OS-specific compile-time branches with `#error` fallbacks. Adding a new platform requires updating this decision table or builds fail.
- `__kmp_resume_if_soft_paused()`, `__kmp_resize_dist_barrier()`, and `__kmp_add_threads_to_team()` use spin loops and wakeups around suspend/barrier state. Incorrect state transitions can hang workers or return before all workers have left/rejoined the team.
- Hidden-helper defaults differ by OS: Linux enables eight hidden-helper threads by default; other platforms default to disabled with zero helper threads. Code using helper arrays must tolerate disabled helpers.
- `__kmp_set_nesting_mode_threads()` assumes nesting arrays allocated by `__kmp_init_nesting_mode()` and topology initialized by middle initialization. The core-count adjustment uses topology ratios and can divide by an earlier level value, so topology invariants matter.
- Disabled-feature export stubs must match exported symbol names expected by build/link scripts. Removing them can break dynamic symbol contracts even when the corresponding feature is off.

## Unresolved Cross-Chunk References

- Lines before 7067 contain the start of `__kmp_do_serial_initialize()`, its local declarations, OMPT pre-init, and any preconditions that lead into this chunk.
- Earlier chunks define root/thread registration, team allocation/freeing, fork-call/join-call orchestration, worker launch, internal shutdown, library registration, and many helpers called here.
- Header definitions for runtime structures, atomics, memory barriers, tracing, task/team ICV setters, OMPT/ITT interfaces, and platform feature macros are outside this source chunk.
- Hidden-helper wait/release/signal functions and hidden-helper task execution paths are outside this chunk, so this report can describe initialization synchronization but not full helper task scheduling semantics.
- Reduction-method constants and packed encoding are external. This chunk selects values but does not show how callers execute the selected reduction protocol.
- Affinity topology classes and mask formatting helpers are outside this chunk; the parser's field names are visible, but the exact topology/mask representation is not.
- Cleanup correctness depends on shutdown paths that call `__kmp_cleanup()` with `__kmp_initz_lock` held; those caller-side guarantees are not visible in this range.
- The file ends in this chunk, so there are no later same-file references after line 9388.

