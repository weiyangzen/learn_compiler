# Research: sources/valgrind/drd/drd_malloc_wrappers.c

## Purpose
`drd_malloc_wrappers.c` replaces client allocation routines so DRD can mark heap ranges as newly usable, stop tracking freed ranges, retain allocation context, and print heap statistics. It is the heap-side bridge between Valgrind's replacement-malloc interface and DRD's race detector memory bitmaps.

## Important APIs/Data Structures
The central structure is `DRD_Chunk`, a Valgrind hash-table node keyed by the client allocation address and storing size plus allocation `ExeContext`. Public entry points include `DRD_(register_malloc_wrappers)`, `DRD_(malloclike_block)`, `DRD_(freelike_block)`, `DRD_(heap_addrinfo)`, and `DRD_(print_malloc_stats)`. Callback fields `s_start_using_mem_callback` and `s_stop_using_mem_callback` delegate memory-lifetime effects to the DRD core.

## Control Flow
`DRD_(register_malloc_wrappers)` constructs `s_malloc_list`, stores callbacks, and registers replacement functions through `VG_(needs_malloc_replacement)`. Allocation wrappers call `new_block()`, which uses `VG_(cli_malloc)`, optionally zeroes memory, then records the block through `DRD_(malloclike_block)`. Free/delete wrappers call `handle_free()`, which requires `DRD_(freelike_block)` to find the chunk. `realloc` handles NULL, zero-size, equal-size, shrink, and grow cases, updating callbacks and the hash table around moves.

## Dependencies
The file depends on Valgrind allocation, hash-table, execution-context, option, and replacement-malloc APIs. It includes `drd_thread.h` only indirectly for thread identifiers and relies on the registered callbacks to affect suppression/conflict-set state.

## Integration Points
`DRD_(heap_addrinfo)` supplies heap allocation metadata for error reporting. `DRD_(freelike_block)` and `DRD_(malloclike_block)` are also usable by client-request paths that model custom allocators as malloc-like blocks.

## Risks
The implementation asserts on unexpected frees through `handle_free()` and on unknown `realloc` blocks, so malformed allocator interception can abort instead of degrading gracefully. `calloc` multiplies `nmemb * size1` without overflow checking in this file. `heap_addrinfo` linearly scans all allocations, which is acceptable for diagnostics but not a constant-time lookup.

## Test/Build Signals
Build signals are Valgrind replacement-malloc compatibility and availability of the expected `VG_(needs_malloc_replacement)` signature. Runtime signals include correct malloc/free counters, allocation contexts in race reports, and no stale memory accesses after the stop-using-memory callback clears freed ranges.
