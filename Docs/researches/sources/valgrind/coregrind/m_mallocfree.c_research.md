# Research: sources/valgrind/coregrind/m_mallocfree.c

## Purpose

`m_mallocfree.c` implements Valgrind core memory allocation without using `sbrk`. It provides arena-based malloc/free services for Valgrind-internal arenas and the client arena, including redzones, optional heap-profiling cost centres, superblock mapping/unmapping, `memalign`, `realloc`, `calloc`, mallinfo-style statistics, sanity checking, and public core wrappers such as `VG_(malloc)` and `VG_(free)`.

## Important APIs/data structures

- `Block` is an intentionally opaque one-byte type used for byte-wise pointer arithmetic over variable-layout allocation records. Block headers encode size and in-use/free state in duplicated low/high size fields.
- `Superblock` is a page-rounded mapped region containing `payload_bytes[]`; it may be splittable or marked `unsplittable` for large allocations that should be unmapped whole.
- `Arena` owns one allocation domain: name, client/non-client flag, effective redzone size, size-class free lists, ordered superblock pointer array, permanent-allocation cursor, deferred reclaim slot, and statistics counters.
- `VG_(arena_malloc)`, `VG_(arena_free)`, `VG_(arena_memalign)`, `VG_(arena_realloc)`, `VG_(arena_realloc_shrink)`, `VG_(arena_calloc)`, `VG_(arena_strdup)`, `VG_(arena_perm_malloc)`, `VG_(arena_malloc_usable_size)`, and `VG_(arena_redzone_size)` are the arena-level service API.
- `VG_(malloc)`, `VG_(free)`, `VG_(calloc)`, `VG_(realloc)`, `VG_(realloc_shrink)`, `VG_(strdup)`, and `VG_(perm_malloc)` are core-arena convenience wrappers.
- `VG_(mallinfo)` and `VG_(mallinfo2)` report client-arena allocation state on supported platforms.
- `VG_(describe_arena_addr)`, `VG_(print_all_arena_stats)`, `VG_(print_arena_cc_analysis)`, and `VG_(sanity_check_malloc_all)` expose diagnostic views.
- `VG_(free_queue_volume)` and `VG_(free_queue_length)` are global counters incorporated into mallinfo accounting.

## Control flow

Initialization is lazy through `ensure_mm_init(aid)`. Non-client arenas are initialized together, using `VG_(clo_profile_heap)` to freeze heap-profiling overhead. The client arena is initialized separately so tools can provide malloc-replacement redzone requirements before the first client allocation.

Allocation normalizes the requested payload size, maps a new superblock if no suitable free block exists, inserts superblocks into an ordered array, splits free blocks when useful, marks the selected block in use, installs redzone bytes, updates statistics, and emits inner Valgrind client requests such as `VALGRIND_MALLOCLIKE_BLOCK`. Freeing validates the arena/block, checks redzones for non-client allocations, marks the client block freed for the inner tool, merges with free neighbours when possible, and either queues/defers a splittable superblock reclaim or immediately unmaps an unsplittable superblock.

The free-list system maps aligned payload sizes to 112 size classes. Small sizes use a direct mapping; large sizes use the generated `pszB_to_listNo_SLOW` decision tree. `swizzle` opportunistically selects a lower-address free block in a class to reduce address-space churn.

`VG_(arena_memalign)` temporarily disables unsplittable allocation, obtains a larger base block, frees its MALLOCLIKE state, splits off a leading fragment, creates an aligned in-use block, and restores loan statistics manually. `VG_(arena_realloc)` only grows by allocating/copying/freeing and handles `NULL`/zero-size special cases. `VG_(arena_realloc_shrink)` can split a normal block or shrink and `munmap` tail pages from an unsplittable superblock.

## Dependencies

The module depends on core basics/assertions/printing/libc helpers, the address-space manager for `mmap`/`munmap`, options for redzone and heap-profiling flags, thread/syscall helpers for OOM reporting, gdbserver/transtab/tool interfaces for diagnostics and translation invalidation, and optional inner Memcheck requests. It uses `VG_(am_mmap_client_heap)`, `VG_(am_mmap_anon_float_valgrind)`, `VG_(am_munmap_client)`, `VG_(am_munmap_valgrind)`, `VG_(discard_translations)`, `VG_(message)`, `VG_(debugLog)`, and standard Valgrind libc wrappers.

## Integration points

- `replacemalloc_core.c` calls the client-arena APIs for replacement malloc.
- Core subsystems allocate from `VG_AR_CORE`, `VG_AR_DINFO`, `VG_AR_DEMANGLE`, `VG_AR_TTAUX`, and client replacement paths allocate from `VG_AR_CLIENT`.
- Address-space manager ownership and translation invalidation are critical when superblocks are mapped, unmapped, or reclaimed.
- Tool interface settings (`VG_(needs).malloc_replacement`, `VG_(tdict).tool_client_redzone_szB`) determine client redzone initialization.
- Inner Valgrind instrumentation uses MALLOCLIKE/FREELIKE/RESIZEINPLACE and memory-accessibility requests around allocator metadata.

## Risks

- Block layout depends on exact alignment, duplicated size fields, redzone elasticity, and optional cost-centre overhead; small arithmetic mistakes corrupt heap structure.
- The client arena redzone size cannot change after first allocation; late tool configuration hits assertions.
- Unsplittable superblocks avoid quadratic memory use but need special handling in free and shrink paths.
- Deferred reclaim and translation invalidation can affect JIT/client executable memory semantics.
- `VG_(arena_calloc)` checks multiplication overflow with assertions, not recoverable error handling.
- Mallinfo counters combine immediate free-list data with external free-queue globals, so stale queue accounting would misreport client heap state.

## Test/build signals

Compile coverage needs all platform conditionals for `mallinfo`, `mallinfo2`, `ENABLE_INNER_CLIENT_REQUEST`, and address-size-dependent layout. Runtime signals include `VG_(sanity_check_malloc_all)`, `DEBUG_MALLOC`, redzone mismatch failures in `blockSane`, OOM diagnostic output, and allocator stats from `VG_(print_all_arena_stats)`. Behavioral tests should exercise normal allocation/free, free-neighbour merging, large unsplittable allocations, `memalign`, shrink realloc, permanent allocation, client arena redzone override, and mallinfo accounting.
