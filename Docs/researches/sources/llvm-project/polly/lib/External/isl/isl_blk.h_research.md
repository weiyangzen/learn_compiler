# Research: sources/llvm-project/polly/lib/External/isl/isl_blk.h

## Purpose

`isl_blk.h` defines the reusable block abstraction for arrays of `isl_int` and exposes the context-backed allocation/cache API implemented in `isl_blk.c`.

## Important APIs/Data Structures

- `struct isl_blk` contains a `size_t size` and `isl_int *data`.
- `ISL_BLK_CACHE_SIZE` fixes the per-context cache capacity at 20 blocks.
- `isl_blk_alloc()`, `isl_blk_extend()`, and `isl_blk_free()` manage block storage.
- `isl_blk_empty()`, `isl_blk_is_error()`, and `isl_blk_clear_cache()` cover sentinel and cache lifecycle operations.

## Control Flow

The header itself has no runtime control flow. It defines the ownership contract: blocks are allocated and freed with an `isl_ctx`, may contain initialized `isl_int` entries up to `size`, and can be returned as empty or error sentinels.

## Dependencies

The header includes `isl_int.h` and forward-declares `struct isl_ctx`. It is C++-compatible through `extern "C"` guards.

## Integration Points

Any isl component needing raw `isl_int` arrays can include this header and use the shared context cache rather than allocating and initializing each array from scratch.

## Risks

Callers must treat `data` as context-owned block storage and must not free it directly. The cache size constant has ABI-like implications for `isl_ctx_private.h` fields. Error and empty states are encoded as struct values rather than pointers, so incorrect sentinel handling can leak or double-clear storage.

## Test/Build Signals

Build signals include consistent definitions between this header and the private context cache layout. Runtime signals are covered by block allocation/free stress tests and by higher-level isl tests that heavily allocate vectors and matrices.
