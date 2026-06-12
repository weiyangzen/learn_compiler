# Research: sources/newlib-cygwin/winsup/cygwin/mm/malloc.cc

## Purpose

`malloc.cc` embeds Doug Lea's dlmalloc 2.8.6 allocator as Cygwin's internal heap implementation. It provides the `dl*` allocation API used by the Cygwin malloc wrapper, plus optional mspace entry points when compiled with `MSPACES`. The file owns low-level chunk layout, bin management, system memory acquisition, trimming, alignment, statistics, and allocation tuning.

## Important APIs and Data Structures

- Public allocation APIs include `dlmalloc()`, `dlfree()`, `dlcalloc()`, `dlrealloc()`, `dlrealloc_in_place()`, `dlmemalign()`, `dlposix_memalign()`, `dlvalloc()`, `dlpvalloc()`, `dlbulk_free()`, `dlmalloc_trim()`, `dlmalloc_usable_size()`, `dlmallinfo()`, `dlmalloc_stats()`, and `dlmallopt()`.
- Optional mspace APIs include `create_mspace()`, `destroy_mspace()`, `create_mspace_with_base()`, `mspace_malloc()`, `mspace_free()`, `mspace_realloc()`, `mspace_calloc()`, `mspace_memalign()`, `mspace_trim()`, and related statistics helpers.
- `struct malloc_chunk` is the fundamental heap unit. Its `prev_foot` and `head` fields encode neighboring size and in-use bits, while `fd` and `bk` are overlaid links for free chunks.
- `struct malloc_tree_chunk` extends `malloc_chunk` for large free chunks, adding child, parent, and bin-index fields for trie-like tree bins.
- `struct malloc_segment` tracks non-contiguous memory regions, their base/size, next link, and flags indicating mmap-backed or externally supplied memory.
- `struct malloc_state` is an allocator arena. It contains small-bin and tree-bin maps, the designated victim chunk, the top chunk, segment list, footprint counters, lock state, and trim/release bookkeeping.
- `struct malloc_params` stores global page size, allocation granularity, mmap and trim thresholds, default flags, and a magic initialization/check value.

## Control Flow

Initialization is lazy. Public paths call `ensure_initialization()` directly or through `sys_alloc()`, which initializes `mparams`, computes page/granularity values, validates compile-time assumptions, initializes the global `gm` state, and sets default flags for locking, mmap, and contiguous-morecore behavior.

`dlmalloc()` normalizes the request to a chunk size, then follows dlmalloc's best-fit strategy. Small allocations first try exact or near-exact smallbins, then the designated victim chunk, tree bins, the top chunk, and finally `sys_alloc()`. Large allocations use tree bins first, then the designated victim, top chunk, direct mmap when above the mmap threshold, and system allocation as the fallback. All successful paths mark the chosen chunk in-use and update remainder chunks or bins.

`dlfree()` converts the user pointer back to a chunk, validates address and in-use state, coalesces backward and forward when adjacent chunks are free, handles directly mmapped chunks with `CALL_MUNMAP()`, merges into the top or designated victim chunk when possible, and otherwise inserts the result into a small bin or tree bin. Large frees periodically call `release_unused_segments()`, and top-chunk growth can trigger `sys_trim()`.

`dlrealloc()` first attempts `try_realloc_chunk()` so the existing chunk can shrink, expand into the top chunk, expand into the designated victim, expand into the next free chunk, or use `mremap` for mmapped chunks. If in-place growth is impossible and movement is allowed, it allocates a new block, copies the smaller old/new payload size, and frees the old block.

`internal_memalign()` over-allocates, chooses an aligned address inside the allocation, releases leading and trailing spare chunks back through `dispose_chunk()`, and adjusts mmapped offsets specially. `dlcalloc()` detects multiplication overflow, delegates to `dlmalloc()`, and clears memory when the returned chunk is not known to come from a zeroing mmap.

System allocation is centralized in `sys_alloc()`. It prefers contiguous `MORECORE` when enabled, then mmap, then non-contiguous `MORECORE`; on Cygwin/Win32 configuration the mmap path maps to `VirtualAlloc()` wrappers and `HAVE_MORECORE` is disabled. New regions initialize or extend the top chunk, merge with adjacent segments, or create a new segment record. `sys_trim()` and `release_unused_segments()` return unused memory through `mremap`, `munmap`, `VirtualFree`, or negative `MORECORE` depending on platform configuration.

## Dependencies

The file is mostly self-contained but depends on platform headers and C runtime primitives selected by macros. Under Win32/Cygwin configuration it includes `<windows.h>` and uses `VirtualAlloc()`, `VirtualQuery()`, `VirtualFree()`, `GetSystemInfo()`, and `GetTickCount()`. Generic builds may use `sbrk`, `mmap`, `munmap`, `mremap`, pthread locks, spin locks, `time`, `memset`, `memcpy`, `fprintf`, `abort`, and `errno`.

When `__CYGWIN__` is defined it includes `cygmalloc.h`, which supplies Cygwin-facing declarations consumed by the wrapper. The compile-time surface is controlled by macros such as `WIN32`, `HAVE_MMAP`, `HAVE_MORECORE`, `USE_LOCKS`, `USE_SPIN_LOCKS`, `MSPACES`, `ONLY_MSPACES`, `FOOTERS`, `PROCEED_ON_ERROR`, `NO_MALLINFO`, and `NO_MALLOC_STATS`.

## Integration Points

`malloc_wrapper.cc` calls the `dl*` entry points while holding Cygwin's external malloc lock, exposing them as the process `malloc`, `free`, `realloc`, `calloc`, alignment, mallopt, and statistics APIs when Cygwin chooses the internal allocator.

The allocator's exported `dlmallinfo()`, `dlmalloc_stats()`, `dlmalloc_trim()`, `dlmallopt()`, and `dlmalloc_usable_size()` back the corresponding libc-visible functions. `MALLOC_FAILURE_ACTION` is the integration hook for setting `ENOMEM` on allocation failure, while direct Win32 mapping wrappers adapt dlmalloc's mmap abstraction to Windows virtual memory.

The optional mspace API can support independent allocator arenas if enabled, but the default global API uses the single static `gm` state. Locking can be internal via dlmalloc `USE_LOCKS`, external via the Cygwin wrapper, or both depending on build flags.

## Risks

The file relies on dense macro invariants for chunk metadata, alignment, and bin maps. Small errors in `head` flags, `prev_foot`, top-chunk handling, or bin unlinking can create heap corruption that may only surface later. The wrapper adds locking around calls, but dlmalloc itself also has optional lock paths; build-flag mismatches can affect concurrency guarantees.

Platform memory assumptions are significant. Cygwin/Win32 disables `MORECORE` and treats `VirtualAlloc()` as mmap, so changes to `HAVE_MORECORE`, granularity, direct mmap, or trimming behavior can alter address-space fragmentation and release semantics. `win32munmap()` requires regions to match committed allocation boundaries; incorrect segment coalescing can make release fail.

`dlposix_memalign()` and wrapper-level `posix_memalign()` validate alignment differently, so behavior changes should be checked against POSIX expectations. `dlmalloc_set_footprint_limit()` uses zero as an internal unlimited marker and inverts some public values; callers relying on limit semantics need regression coverage. The implementation has old public-domain upstream code style, making broad refactors high risk.

## Test and Build Signals

Build signals include compiling this file under the active Cygwin configuration with the expected macro set, especially `WIN32`, `HAVE_MMAP`, `HAVE_MORECORE`, `MALLOC_ALIGNMENT`, `NO_MALLINFO`, and `USE_LOCKS`. Link signals include all wrapper-referenced symbols resolving: `dlmalloc`, `dlfree`, `dlrealloc`, `dlcalloc`, `dlmemalign`, `dlvalloc`, `dlmalloc_usable_size`, `dlmalloc_trim`, `dlmallopt`, `dlmalloc_stats`, and `dlmallinfo`.

Runtime signals include successful allocation/free/reallocation stress tests across small bins, tree bins, top-chunk extension, direct mmap-sized allocations, alignment APIs, `calloc` overflow handling, trim/statistics calls, and repeated allocate/free cycles without heap checks aborting. Cygwin-specific signals include correct operation through `malloc_wrapper.cc`, correct `ENOMEM` behavior on failure, and no deadlocks when allocation happens from multiple threads under the wrapper lock.
