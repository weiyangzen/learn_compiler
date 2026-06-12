# Research: sources/llvm-project/openmp/runtime/src/kmp_alloc.cpp

## Purpose

`kmp_alloc.cpp` centralizes memory allocation for the OpenMP runtime. It contains the legacy per-thread `bget` pool allocator, Fortran/C `kmpc_*` pool allocation entry points, internal thread allocation wrappers, OpenMP 5.0 allocator support, OpenMP 6.0 target memory-space/resource support, generic runtime heap allocation helpers, and an optional fast-memory cache for small per-thread blocks.

The file is deliberately conditional. The bget allocator is compiled under `KMP_USE_BGET`; hwloc memory binding is compiled under `KMP_HWLOC_ENABLED`; memkind support is loaded dynamically on supported Unix dynamic-library builds; target allocator hooks are resolved with `KMP_DLSYM`; and the fast free-list cache is compiled under `USE_FAST_MEMORY == 3`.

## Important APIs and Data Structures

- `bget`, `bgetz`, `bgetr`, `brel`, `bpool`, and `bectl` implement private per-thread pooled allocation. They manage free blocks, direct acquisition for oversized requests, realloc-by-copy, zeroing allocation, pool expansion, and release.
- `thr_data_t` is the per-thread bget state stored in `kmp_info_t::th.th_local.bget_data`. It owns binized free lists, statistics, acquire/release callbacks, allocation mode, expansion size, pool length, and the delayed `last_pool`.
- `bhead_t`, `bfhead_t`, and `bdhead_t` are the block headers. `bhead_t` stores owner thread, previous-free offset, and signed size; `bfhead_t` adds free-list links; `bdhead_t` wraps directly acquired oversized blocks.
- `bget_bin_size` and `MAX_BGET_BINS` define coarse free-list buckets from cache-line-sized blocks through 32 MB. `bget_get_bin` maps sizes to buckets.
- `__kmp_initialize_bget`, `__kmp_finalize_bget`, `kmpc_set_poolsize`, `kmpc_get_poolsize`, `kmpc_set_poolmode`, `kmpc_get_poolmode`, `kmpc_get_poolstat`, and `kmpc_poolprint` expose initialization, finalization, tuning, stats, and diagnostics for the bget pool.
- `kmpc_malloc`, `kmpc_aligned_malloc`, `kmpc_calloc`, `kmpc_realloc`, and `kmpc_free` are user-facing pool allocation wrappers. They store the actual allocated pointer immediately before the returned user pointer, which lets aligned allocations free the original bget allocation.
- `___kmp_thread_malloc`, `___kmp_thread_calloc`, `___kmp_thread_realloc`, and `___kmp_thread_free` are internal thread-scoped wrappers around the bget functions.
- `kmp_tgt_allocator_t` dynamically binds OpenMP target-runtime allocation functions such as `__tgt_get_mem_resources`, `__tgt_omp_alloc`, and `__tgt_omp_free`.
- `kmp_tgt_memspace_list_t` interns target memory-space objects by sorted resource IDs and parent memory space, with a runtime lock protecting the list.
- `kmp_allocator_t` objects are allocated by `__kmpc_init_allocator` and populated from OpenMP allocator traits such as alignment, pool size, fallback policy, partition/membind, pinning, target device, target access, atomic scope, and part size.
- `kmp_mem_desc_t` is the descriptor stored immediately before pointers returned by OpenMP allocator APIs. It records the underlying allocation pointer, allocated size, original requested size, aligned pointer, and allocator actually used after fallback.
- `kmp_mem_descr_t` is the older internal descriptor used by `___kmp_allocate_align`, `___kmp_allocate`, `___kmp_page_allocate`, and `___kmp_free`.
- Under `USE_FAST_MEMORY == 3`, `___kmp_fast_allocate`, `___kmp_fast_free`, `__kmp_initialize_fast_memory`, and `__kmp_free_fast_memory` maintain small block caches in `kmp_info_t::th.th_free_lists`.

## Control Flow

The bget path starts with `__kmp_initialize_bget`, which allocates or resets `thr_data_t`, initializes every free-list sentinel, initializes the cross-thread free lock when needed, and installs `malloc`/`free` expansion callbacks with `__kmp_malloc_pool_incr`. `bget` first dequeues blocks that other threads released to this thread, rounds the requested size to `SizeQuant`, scans bins according to FIFO/LIFO/best-fit mode, splits a free block when enough space remains, or consumes the whole block. If no free block fits, it optionally calls a compaction callback, acquires a new pool block through `acqfcn`, or directly acquires oversized storage using `bdhead_t`.

`brel` reverses that process. It detects directly acquired blocks by zero `bsize` and releases them through `relfcn`. For normal blocks, it compares the owning thread stored in the header with the current thread. Cross-thread frees are enqueued on the owner with either compare-and-swap or a lock, and the owner later drains that queue with `__kmp_bget_dequeue`. Same-thread frees mark the block free, coalesce with adjacent free blocks using `prevfree` and signed `bsize`, update free-list bins, and may release whole expansion blocks while keeping one last pool until finalization.

The `kmpc_malloc` family is a thin compatibility layer over bget. Allocation asks `__kmp_entry_thread()` for the allocating thread, over-allocates enough space to save the actual pointer, and returns the word after that saved pointer. `kmpc_aligned_malloc` additionally aligns within a larger bget allocation. `kmpc_free` requires runtime initialization, drains queued bget frees for the current thread, reads the saved pointer, and calls `brel`.

OpenMP allocator flow starts at `__kmpc_init_allocator`, which creates a `kmp_allocator_t`, applies default trait values, interprets caller-provided traits, and chooses memkind, hwloc, target-memory, or null allocator availability according to the requested memory space. `__kmp_alloc` then resolves `omp_null_allocator` to the thread default, computes descriptor and alignment overhead, handles target-specific allocators immediately when possible, otherwise selects hwloc, memkind, or bget-backed thread allocation. It enforces custom pool-size accounting with atomic add/subtract and follows fallback policies: default memory, null return, abort assertion, or recursive allocation through a fallback allocator. After allocation it optionally pins memory through target hooks, writes `kmp_mem_desc_t` just before the aligned returned pointer, and returns the aligned pointer.

`__kmp_calloc` checks multiplication overflow before delegating to `__kmp_alloc` and zeroing the user span. `__kmp_realloc` allocates a new block, reads the old descriptor, copies the smaller of old and new sizes, and frees the old block only after the new allocation succeeds. `___kmpc_free` identifies target memory that must go straight to target deallocation hooks; otherwise it reads `kmp_mem_desc_t`, unlocks pinned memory when needed, decrements pool accounting for custom allocators, and frees through hwloc, memkind, or `__kmp_thread_free`.

The generic runtime allocation helpers are independent of OpenMP allocator handles. `___kmp_allocate_align` always returns zero-filled aligned memory and stores a `kmp_mem_descr_t` descriptor before the returned pointer. `___kmp_free` validates and frees the original allocation pointer from that descriptor, with debug fill support.

Fast memory, when enabled, maps small requests into 2, 4, 16, or 64 `DCACHE_LINE` buckets. Allocation first pops the thread-local no-sync list, then atomically steals the sync list populated by other threads, then falls back to bget. Freeing returns same-thread blocks to the no-sync list, batches other-thread frees into owner-specific queues, pushes full queues to the owner sync list with compare-and-swap, and releases large blocks directly to bget.

## Dependencies

The file includes `kmp.h`, `kmp_io.h`, and `kmp_wrapper_malloc.h`. Through those headers it depends on the runtime thread model (`kmp_info_t`, `kmp_team_t`, task ICVs, default allocator fields), locks, atomic compare-and-store macros, tracing/inform/warning/fatal macros, memory barriers, source-location allocation macros, OpenMP allocator and memory-space handle definitions, global runtime state, and wrappers around `malloc`, `free`, `dlopen`, `dlsym`, and `dlclose`.

External optional dependencies are hwloc, memkind, and the offload runtime. Hwloc is used for memory binding and generic `hwloc_alloc`/`hwloc_free` paths when `KMP_HWLOC_ENABLED` and `__kmp_hwloc_available` are true. Memkind is loaded dynamically as `libmemkind.so` on supported Unix builds and provides high-bandwidth, interleaved, huge-page, and DAX/pmem allocation kinds. Offload and target memory support is resolved by symbol lookup for `llvm_omp_target_alloc_*`, `llvm_omp_target_free_*`, `llvm_omp_target_lock_mem`, `llvm_omp_target_unlock_mem`, `__tgt_get_mem_resources`, `__tgt_omp_alloc`, and `__tgt_omp_free`.

The code also relies on compile-time constants and feature gates including `KMP_USE_BGET`, `USE_CMP_XCHG_FOR_BGET`, `USE_QUEUING_LOCK_FOR_BGET`, `KMP_OS_WINDOWS`, `KMP_ARCH_X86`, `KMP_ARCH_SPARC`, `KMP_HAVE_QUAD`, `KMP_DYNAMIC_LIB`, `KMP_OS_DARWIN`, `KMP_DEBUG`, `BufStats`, and `USE_FAST_MEMORY`.

## Integration Points

This file is a runtime allocation hub. Thread lifecycle code calls `__kmp_initialize_bget`, `__kmp_finalize_bget`, `__kmp_initialize_fast_memory`, and `__kmp_free_fast_memory`. Other runtime subsystems use `__kmp_allocate`, `__kmp_free`, `__kmp_thread_malloc`, `__kmp_thread_free`, and fast allocation macros declared in `kmp.h`. Compiler-generated OpenMP runtime calls enter through `__kmpc_alloc`, `__kmpc_aligned_alloc`, `__kmpc_calloc`, `__kmpc_realloc`, `__kmpc_free`, `__kmpc_init_allocator`, `__kmpc_destroy_allocator`, `__kmpc_set_default_allocator`, and `__kmpc_get_default_allocator`.

Target memory integration is split between predefined target allocators, custom target memory spaces above `kmp_max_mem_space`, and the target memory-space list. `__kmp_get_devices_memspace`, `__kmp_get_devices_allocator`, `__kmp_get_memspace_num_resources`, and `__kmp_get_submemspace` provide the runtime-side support for device/resource based memory-space handles.

Allocator trait integration maps OpenMP-standard traits into `kmp_allocator_t` fields and then into backend-specific behavior. Alignment affects descriptor placement; pool size affects atomic accounting; fallback controls retry behavior; partition can become hwloc membind or memkind selection; pinned memory invokes target lock/unlock hooks; target access and device traits are stored for target-oriented semantics.

Diagnostics integrate with runtime tracing and printing. `KE_TRACE`, `KC_TRACE`, `KMP_DEBUG_ASSERT`, `KMP_ASSERT`, `KMP_WARNING`, `KMP_INFORM`, `KMP_FATAL`, and `__kmp_printf_no_lock` expose allocator state, errors, and unsupported allocator paths.

## Risks

The bget allocator is pointer-arithmetic heavy. Its correctness depends on signed block sizes, `prevfree` offsets, sentinels, alignment guarantees, and no accidental corruption of free-list links. Small errors can manifest as coalescing across pool boundaries, wrong-bin insertion, double-free behavior, or freeing an owner-thread block from the wrong thread.

Cross-thread release paths are sensitive to memory ordering. `__kmp_bget_enqueue` must publish the next pointer before exposing the new list head, and `__kmp_bget_dequeue` must atomically detach the list. The lock-free path depends on `KMP_COMPARE_AND_STORE_PTR`, `TCR_PTR`, `TCR_SYNC_PTR`, and `KMP_CPU_PAUSE` semantics being correct for every supported target.

Several arithmetic paths can overflow if guards are missed. The modern `__kmp_calloc` path checks `nmemb * size`, but the older `kmpc_calloc` path passes `nelem * elsize + sizeof(ptr)` to bget without the same explicit overflow guard. `__kmp_alloc` computes `size + descriptor + alignment`; callers and fallback paths rely on size assumptions and later descriptor assertions.

Fallback behavior is recursive for `omp_atv_allocator_fb`. Cycles are guarded only by assertions such as `al != al->fb_data`, so release builds could still be vulnerable if invalid allocator objects are constructed. Pool accounting must be decremented on all failed and freed custom-allocator paths; missed decrements would cause false exhaustion.

Backend availability changes behavior substantially. Builds without hwloc or memkind warn or return null for specialized predefined allocators; target allocators return raw target pointers and bypass host descriptors; custom target memory spaces above `kmp_max_mem_space` are delegated entirely to offload runtime hooks. Tests need to cover both present and absent backend cases.

Pinned memory uses optional target lock/unlock hooks. The allocation path may lock `desc.size_a` for host-accessible allocations, while fallback-recursive paths may lock returned user sizes in some branches. Free uses `desc.ptr_alloc` and the allocator actually recorded in the descriptor. Any mismatch can create leaks, stale pins, or unlock failures.

`__kmp_hwloc_alloc_membind` allocates a hwloc bitmap and frees it only on the early `hwloc_get_cpubind` failure path; after successful binding setup the local mask is not freed before returning. If that behavior is not intentional or handled by hwloc ownership semantics elsewhere, repeated allocations could leak bitmap objects.

Fast-memory cleanup assumes bget internals and comments state it walks underlying bget structures. This creates tight coupling between `USE_FAST_MEMORY == 3` and `KMP_USE_BGET` layout assumptions. It also overloads descriptor fields for owner thread and queue length, which makes invariants non-obvious.

## Test and Build Signals

Compile-time coverage should include combinations for `KMP_USE_BGET`, `KMP_HWLOC_ENABLED`, supported and unsupported memkind dynamic loading, target memory hooks available and unavailable, and `USE_FAST_MEMORY == 3`. The file contains many conditional sections that can silently rot if only the default configuration is built.

Runtime debug builds provide strong local signals through `KMP_DEBUG_ASSERT` checks for alignment, free-list linkage, owner-thread identity, block signs, pool sentinels, descriptor consistency, pool accounting, and allocator fallback invariants. `BufStats` counters also check expansion-block accounting with `numpblk == numpget - numprel`.

Behavioral tests should exercise normal allocation/free, zero allocation, aligned allocation, realloc grow/shrink/null/zero cases, cross-thread frees, pool-size and pool-mode controls, whole-pool release at finalization, allocator trait fallback modes, high-bandwidth and large-capacity memory spaces with and without backends, target-memory predefined allocators, device-derived memory spaces, pinned memory lock/unlock, and fast-memory same-thread and other-thread cache paths when enabled.

The source emits useful traces through `KE_TRACE` and `KC_TRACE`, diagnostics through `KMP_WARNING(OmpNoAllocator, ...)`, `KMP_INFORM(TargetMemNotAvailable)`, and fatal allocation failure via `KMP_FATAL(OutOfHeapMemory)`. `kmpc_get_poolstat` and `kmpc_poolprint` are direct inspection hooks for bget free space and free-list contents.
