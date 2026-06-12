# Research: sources/valgrind/memcheck/mc_malloc_wrappers.c

## Purpose

This file implements Memcheck's heap allocation wrappers and memory-pool tracking. It records client allocations in shadow metadata, updates addressability and definedness bits, handles free/realloc/delete semantics, preserves recently freed blocks to improve dangling-pointer detection, and prints heap usage summaries.

It is also the bridge between client-visible allocator operations and Memcheck internals: allocation kinds, stack traces, redzones, xtree memory accounting, mempool client requests, leak-check-visible block metadata, and error recording all converge here.

## Important APIs And Data Structures

- `MC_(malloc_list)`: hash table of live heap allocations keyed by client address.
- `MC_(mempool_list)`: hash table of memory pools keyed by pool address.
- `MC_(chunk_poolalloc)`: pool allocator used for `MC_Chunk` metadata.
- `MC_Chunk`: allocation metadata storing client data address, size, alignment, allocation kind, next pointer for free queues, and allocation/free stack contexts.
- `MC_Mempool`: pool metadata storing pool address, redzone size, zeroing behavior, auto-free behavior, metapool status, and a hash table of pool chunks.
- `freed_list_start[2]` and `freed_list_end[2]`: delayed-free queues split into big-block and small-block lists.
- Counters `cmalloc_n_mallocs`, `cmalloc_n_frees`, and `cmalloc_bs_mallocd`: heap summary statistics.
- `MC_(Malloc_Redzone_SzB)`: global redzone size used by ordinary heap wrappers.

Important exported wrapper functions include:

- Allocation: `MC_(malloc)`, `MC_(calloc)`, `MC_(memalign)`, `MC_(__builtin_new)`, `MC_(__builtin_new_aligned)`, `MC_(__builtin_vec_new)`, `MC_(__builtin_vec_new_aligned)`.
- Freeing: `MC_(free)`, `MC_(__builtin_delete)`, `MC_(__builtin_delete_aligned)`, `MC_(__builtin_vec_delete)`, `MC_(__builtin_vec_delete_aligned)`, `MC_(handle_free)`.
- Reallocation and sizing: `MC_(realloc)`, `MC_(malloc_usable_size)`, `MC_(handle_resizeInPlace)`.
- Stack context accessors: `MC_(allocated_at)`, `MC_(freed_at)`, `MC_(set_allocated_at)`, `MC_(set_freed_at)`, `MC_(n_where_pointers)`.
- Mempools: `MC_(create_mempool)`, `MC_(destroy_mempool)`, `MC_(mempool_alloc)`, `MC_(mempool_free)`, `MC_(mempool_trim)`, `MC_(move_mempool)`, `MC_(mempool_change)`, `MC_(mempool_exists)`.
- Reporting: `MC_(xtmemory_report)`, `MC_(print_malloc_stats)`, `MC_(get_cmalloc_n_frees)`.

## Control Flow

Ordinary allocations flow through `MC_(new_block)`. The wrapper validates fishy sizes, obtains client memory through `VG_(cli_malloc)` unless the allocation is a custom mempool block, optionally zeroes or fill-patterns the payload, records allocation statistics, creates an `MC_Chunk`, inserts it into the relevant hash table, and marks the payload as defined or undefined with an origin tag.

Ordinary frees flow through `MC_(handle_free)`. The code increments the free counter, removes the chunk from `MC_(malloc_list)`, records an invalid free if lookup fails, checks for mismatched allocation/free kinds, then calls `die_and_free_mem`. That helper optionally fills freed memory, marks payload plus redzones noaccess, records the free stack, and queues the block on a delayed-free list instead of immediately releasing it.

The delayed-free queue is managed by `add_to_freed_queue` and `release_oldest_block`. Blocks are divided into big and small lists using `MC_(clo_freelist_big_blocks)`. Queue volume is tracked with `VG_(free_queue_volume)`, and old blocks are physically released when later allocation creates pressure beyond `MC_(clo_freelist_vol)`.

`MC_(realloc)` removes the old block, handles `NULL` as malloc, optionally treats size-zero realloc as free based on configuration, allocates a new block, copies payload bytes and shadow address-range state, marks any grown tail undefined, marks redzones noaccess, and queues the old block as freed. If new allocation fails, it reinserts the old chunk.

Mempool operations maintain separate chunk tables under each `MC_Mempool`. Creation allocates and validates pool metadata. Pool allocation creates custom `MC_Chunk` entries and marks redzones. Pool free removes a chunk, optionally auto-frees ordinary malloc blocks contained inside it, and queues the custom chunk as freed. Trim converts a pool to an extent by deleting outside chunks and shrinking overlapping chunks. Move and change update pool or chunk addresses.

Stack-trace storage is controlled by `MC_(clo_keep_stacktraces)`. Depending on the configured mode, chunks store no contexts, allocation only, free only, allocation-then-free, or both allocation and free contexts. Full xtree memory profiling hooks allocation, free, and resize events.

## Dependencies

This file depends heavily on Valgrind tool APIs included at the top of the file:

- Hash tables, pool allocation, malloc/free wrappers, assertions, printing, process state, options, stack traces, xarrays, and xtree memory APIs through `pub_tool_*` headers.
- Memcheck declarations and shared constants through `mc_include.h`.
- Client memory operations such as `VG_(cli_malloc)`, `VG_(cli_free)`, `VG_(memset)`, and `VG_(memcpy)`.
- Shadow-memory operations such as `MC_(make_mem_defined)`, `MC_(make_mem_undefined_w_otag)`, `MC_(make_mem_noaccess)`, `MC_(copy_address_range_state)`, and `MC_(check_mem_is_noaccess)`.
- Error reporting functions such as `MC_(record_free_error)`, `MC_(record_freemismatch_error)`, `MC_(record_fishy_value_error)`, `MC_(record_realloc_size_zero)`, and `MC_(record_illegal_mempool_error)`.
- Configuration variables such as `MC_(clo_malloc_fill)`, `MC_(clo_free_fill)`, `MC_(clo_freelist_vol)`, `MC_(clo_freelist_big_blocks)`, `MC_(clo_keep_stacktraces)`, `MC_(clo_show_mismatched_frees)`, and `MC_(clo_show_realloc_size_zero)`.

## Integration Points

The wrappers integrate with replacement malloc/free machinery through the exported `MC_` functions. They also integrate with Memcheck's shadow-state engine by marking allocations addressable/defined or addressable/undefined, and by making redzones and freed memory noaccess.

The allocation tables are integration points for later diagnostics. Invalid frees, mismatched frees, use-after-free bracketing, leak checking, and heap summaries all depend on accurate `MC_Chunk` insertion, removal, and delayed-free queue handling.

Mempool support integrates with client requests that define custom allocators. The code treats mempool chunks as `MC_AllocCustom`, keeps them in pool-local hash tables, and supports metapool auto-free behavior for malloc blocks contained within pool blocks.

Xtree memory reporting integrates through `VG_(XTMemory_Full_alloc)`, `VG_(XTMemory_Full_free)`, `VG_(XTMemory_Full_resize_in_place)`, and `VG_(XTMemory_report)`. Heap summary output integrates with both normal text output and XML output.

## Risks

- Metadata correctness is critical. Missing a hash-table insert or remove can cause false leak reports, missed invalid frees, or stale allocation contexts.
- The delayed-free queue intentionally keeps freed client memory around. Queue-volume logic must remain consistent or memory can be released too early for diagnostics or retained too long.
- Mismatched free reporting temporarily reinserts a chunk into `MC_(malloc_list)`. That sequence is delicate because it changes global allocation state while reporting an error.
- `realloc` must copy both bytes and shadow state. Incorrect ordering could lose origins, fail to mark grown bytes undefined, or fail to protect the old block.
- Mempool trim logic manipulates extents and chunk keys while iterating over a snapshot array. Boundary mistakes could mark live memory noaccess or retain dead memory as addressable.
- The code assumes shadow metadata allocated by Valgrind remains noaccess to the client. The explicit panic checks show that exposing metadata would interfere with leak checking.
- Allocation-kind checks depend on exact `MC_AllocKind` values. New/delete/delete[] mismatches are reported but the code continues freeing, so diagnostic correctness and state cleanup both matter.
- Full xtree memory mode depends on allocation contexts being present when free or resize reporting occurs.

## Test And Build Signals

Build signals include successful compilation against the many `pub_tool_*` APIs and `mc_include.h`, plus correct linkage for all exported `MC_` wrapper symbols. The file has no standalone test harness.

Behavioral test signals should cover ordinary malloc/free/calloc/memalign/new/delete paths, mismatched free detection, invalid free detection, realloc growth and shrink behavior, size-zero realloc behavior under both policy settings, malloc and free fill options, redzone noaccess behavior, and `malloc_usable_size`.

Mempool test signals should cover create/destroy, duplicate creation panic behavior, illegal pool operations, pool alloc/free, trim of contained/outside/intersecting chunks, move/change behavior, auto-free metapools, and sanity checking for overlapping chunks.

Reporting signals include text and XML heap summaries, `MC_(get_cmalloc_n_frees)`, and xtree memory reports that enumerate live malloc-list blocks with allocation contexts.
