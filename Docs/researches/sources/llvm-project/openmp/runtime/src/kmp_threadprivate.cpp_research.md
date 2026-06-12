# Research: sources/llvm-project/openmp/runtime/src/kmp_threadprivate.cpp

## Purpose

`kmp_threadprivate.cpp` implements OpenMP `threadprivate` storage support. It maps a global/common-block address to each thread's private copy, records POD templates or C++ constructor/destructor metadata, initializes private copies on demand, destroys per-thread objects at thread shutdown, and maintains a compiler-facing cache for fast repeated lookups.

## Important APIs/Data Structures

- `__kmp_threadprivate_d_table` is the global `shared_table` indexed by `KMP_HASH(address)`. Its `shared_common` nodes hold the original global address, size, POD initialization template, optional object prototype, constructor/copy-constructor/destructor thunks, vector metadata, and links.
- Each thread owns a `common_table` at `kmp_info_t::th.th_pri_common`, with `private_common` nodes mapping global addresses to that thread's private address.
- `__kmp_threadprivate_find_task_common` and `__kmp_find_shared_task_common` search per-thread and global hash chains.
- `__kmp_init_common_data` creates a `private_data` template from nonzero original storage; zero-filled originals are represented without allocating a data block.
- `__kmp_copy_common_data` copies or zero-fills one or more template chunks into a private object.
- `__kmp_common_initialize`, `__kmp_common_destroy`, and `__kmp_common_destroy_gtid` initialize global tables and run registered destructors.
- `kmp_threadprivate_insert_private_data` records a serial-region POD template for a global address.
- `kmp_threadprivate_insert` creates a per-thread `private_common` node, allocates private storage for non-primary threads, and initializes it from constructors, copy constructors, or POD templates.
- `__kmpc_threadprivate_register` and `__kmpc_threadprivate_register_vec` register scalar or vector constructor/destructor thunks for compiler-generated C++ threadprivate objects.
- `__kmpc_threadprivate` and `__kmpc_threadprivate_cached` are compiler-facing lookup/allocation entry points.
- `kmp_cached_addr_t`, `__kmp_threadprivate_resize_cache`, and `__kmp_cleanup_threadprivate_caches` manage per-thread pointer caches supplied by compiler call sites.

## Control Flow

Initialization is explicit. `__kmp_common_initialize` clears the global shared table, resets the cache list, and marks common support initialized while the serial initialization lock is held.

For a serial-region access, `__kmpc_threadprivate` stores a global template through `kmp_threadprivate_insert_private_data` and returns the original address. In an active parallel region, it first searches the current thread's private hash table. If no private copy exists, `kmp_threadprivate_insert` creates one under `__kmp_global_lock`.

Insertion first ensures the global `shared_common` descriptor exists. If constructor metadata was registered before the first data access, insertion fills in missing size and creates an object prototype with the copy constructor when needed. The primary/uber thread normally maps the private address back to the original global address; other threads allocate a block of `cmn_size`. After releasing the global lock, the new node is added to the thread hash and linear private list, then initialized using vector or scalar constructors, copy constructors from `obj_init`, or POD copy/zero templates.

Constructor registration is one-way. `__kmpc_threadprivate_register` and `_register_vec` add a `shared_common` node only if the address was not already known. They store scalar or vector constructor, copy-constructor, destructor, vector length, and vector flag fields for later insertion and destruction.

Destruction is split by scope. `__kmp_common_destroy_gtid` walks one thread's private list, finds the global descriptor, and invokes vector or scalar destructors for non-uber/non-initial threads. `__kmp_common_destroy` is a broader all-thread destructor path that is currently marked unused and clears global table buckets.

The cached path lazily creates a `void **` array sized by `__kmp_tp_capacity`, records it in `__kmp_threadpriv_cache_list`, publishes it to the compiler-provided cache pointer, and stores per-GTID private addresses after calling the regular `__kmpc_threadprivate` path. Cache resize allocates a larger array for each active cached address, copies old entries, prepends the new cache node, and uses compare-and-store to update the compiler cache pointer if it still points at the old cache.

## Dependencies

- Includes `kmp.h` for `shared_common`, `private_common`, `private_data`, hash table constants, `kmp_info_t`, runtime globals, locks, atomics, allocation helpers, GTID predicates, and constructor/destructor typedefs.
- Includes `kmp_i18n.h` for fatal diagnostics such as inconsistent common-block sizes.
- Includes `kmp_itt.h` for `KMP_ITT_IGNORE` wrappers around cache allocation.
- Uses global runtime state including `__kmp_threads`, `__kmp_root`, `__kmp_all_nth`, `__kmp_threads_capacity`, `__kmp_init_common`, `__kmp_init_gtid`, `__kmp_init_serial`, `__kmp_foreign_tp`, `__kmp_threadpriv_cache_list`, `__kmp_tp_cached`, `__kmp_tp_capacity`, `__kmp_global_lock`, and `__kmp_tp_cached_lock`.
- Uses `__kmp_allocate`, `__kmp_free`, `KMP_MEMCPY`, `KMP_COMPARE_AND_STORE_PTR`, `TCR_PTR`, `TCW_PTR`, memory barriers, and trace/assert/fatal macros.

## Integration Points

Compiler-generated threadprivate accesses call `__kmpc_threadprivate` or `__kmpc_threadprivate_cached`. C++ threadprivate declarations with constructors or destructors call `__kmpc_threadprivate_register` or `__kmpc_threadprivate_register_vec` before per-thread copies are needed.

Runtime thread lifecycle code initializes common support during serial initialization, calls `__kmp_common_destroy_gtid` when a worker thread exits, may resize caches when thread capacity grows, and calls `__kmp_cleanup_threadprivate_caches` during shutdown.

The allocator subsystem provides all descriptor, private-object, and cache memory. The code relies on `__kmp_allocate` returning zero-filled memory for many fields that are commented rather than explicitly initialized.

Foreign-threadprivate behavior is controlled by `__kmp_foreign_tp`, which changes which GTIDs are treated as initial/primary and therefore whether the original address or an allocated copy is used.

## Risks

The global table and per-thread tables are keyed only by address hash and exact global address. Incorrect original addresses from compiler lowering or stale addresses after dynamic loading would produce wrong sharing or duplicate private copies.

Memory ownership is long-lived. Private copies and shared descriptors are generally not freed during normal execution, and cache cleanup only frees cache arrays. That matches runtime lifetime assumptions but can look like leaks in long-running embedding scenarios.

Many `shared_common` fields rely on zero-initialization from `__kmp_allocate`. Changing allocator behavior or adding fields without initialization can affect constructor/destructor selection.

Destructor behavior excludes primary/uber threads unless copy constructors created separate object prototypes. Misclassifying GTIDs through `__kmp_foreign_tp`, `KMP_INITIAL_GTID`, or `KMP_UBER_GTID` can skip or double-call destructors.

Cache resize publishes new cache arrays while old arrays remain linked but marked inactive. Incorrect compiler cache pointer behavior or missed compare-and-store updates can leave callers using old capacity.

The code asserts that copy constructors are zero for current code generation in registration routines, but later insertion still contains copy-constructor handling. This mismatch indicates legacy compatibility paths that need targeted tests before refactoring.

## Test/Build Signals

Tests should cover POD threadprivate data initialized to zero and nonzero values, serial-region access before parallel access, repeated parallel accesses on the same thread, different private addresses for worker threads, and original-address reuse for primary/uber threads.

C++ tests should cover scalar constructors/destructors, vector constructors/destructors, copy-constructor registration behavior expected by the compiler, object initialization in parallel regions, and destructor calls at thread exit.

Cache tests should cover `__kmpc_threadprivate_cached` with null compiler caches, repeated calls reusing an existing cache for the same global address, cache resize after thread-capacity growth, and cleanup resetting compiler cache pointers.

Build/debug signals include `KMP_DEBUG_ASSERT` checks for initialization state and inactive serial regions, `KMP_FATAL(RTLNotInitialized)`, `KMP_FATAL(TPCommonBlocksInconsist)`, and successful builds with ITT tracing enabled or disabled.
