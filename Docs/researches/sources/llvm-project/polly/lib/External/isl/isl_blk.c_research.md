# Research: sources/llvm-project/polly/lib/External/isl/isl_blk.c

## Purpose

`isl_blk.c` implements a small reusable block allocator for arrays of `isl_int`. It amortizes initialization and clearing of multi-precision integer storage by caching freed blocks in `isl_ctx`.

## Important APIs/Data Structures

- `isl_blk_empty()` returns the neutral empty block.
- `isl_blk_is_error()` recognizes allocation failure sentinels.
- `isl_blk_alloc()` obtains a block of at least the requested size, preferably from the context cache.
- `isl_blk_extend()` grows an existing block while initializing new `isl_int` elements.
- `isl_blk_free()` returns blocks to the context cache or frees them immediately.
- `isl_blk_clear_cache()` releases every cached block in a context.

## Control Flow

Allocation starts with an empty block, searches the context cache for an exact or suitably sized block, and evicts stale oversized entries after repeated misses. The selected block is extended with `isl_realloc_array()` if necessary, and any new `isl_int` elements are initialized. Freeing ignores empty/error sentinels, caches blocks until `ISL_BLK_CACHE_SIZE` is reached, and otherwise clears each `isl_int` before freeing the memory.

## Dependencies

This file depends on `isl_blk.h` for the block type and `isl_ctx_private.h` for context cache fields, allocation helpers, and miss counters. It also depends on the `isl_int_init()` and `isl_int_clear()` lifecycle.

## Integration Points

The block cache is owned by `isl_ctx`, so all users sharing a context share this allocation pool. It supports lower-level isl matrix, vector, and constraint code that needs temporary or resizable integer arrays.

## Risks

Every initialized `isl_int` element must be cleared exactly once. Returning blocks to the wrong context would corrupt cache ownership. The cache selection policy may retain large blocks longer than expected, while the miss-based eviction is tuned heuristically. `block.size` is a `size_t`, but the error sentinel stores `-1`, so callers must use `isl_blk_is_error()` rather than comparing sizes casually.

## Test/Build Signals

Build signals include compilation with the configured `isl_int` backend. Runtime signals include allocation, extension, cache reuse, cache eviction after misses, and clean shutdown through `isl_blk_clear_cache()` without leaks under sanitizer or valgrind-style runs.
