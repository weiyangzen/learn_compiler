# Research: sources/newlib-cygwin/newlib/libc/stdlib/_mallocr.c

## Purpose
`_mallocr.c` is newlib's Doug Lea malloc implementation body, parameterized so wrapper files can compile only selected allocation APIs or the full allocator.

## Important APIs/Data Structures
Depending on `DEFINE_*` macros it defines `_malloc_r`, `_free_r`, `_realloc_r`, `_calloc_r`, `_memalign_r`, `_valloc_r`, `_pvalloc_r`, `_mallinfo_r`, `_mallopt_r`, `_malloc_trim_r`, `_malloc_usable_size_r`, and `_malloc_stats_r`. Core data structures include `struct malloc_chunk`, free-bin array `av_`, `top`, `last_remainder`, chunk header bits `PREV_INUSE` and `IS_MMAPPED`, and `struct mallinfo` counters.

## Control Flow
Allocation pads requests to aligned chunk sizes, tries small and large bins, splits suitable chunks, and extends the top chunk via `MORECORE` when needed. Freeing coalesces adjacent free chunks, inserts chunks into bins, releases mmapped chunks, and may trim top memory. Realloc grows in place when possible, otherwise allocates/copies/frees. Memalign over-allocates, finds an aligned interior chunk, and frees leading/trailing remainders. Calloc checks multiplication overflow, allocates, and zeroes non-fresh memory.

## Dependencies
It depends on `newlib.h`, `sys/config.h`, `reent.h`, `errno.h`, `limits.h`, optional `windows.h`, stdio for stats, `__malloc_lock`, `__malloc_unlock`, `_sbrk_r` as `MORECORE`, optional mmap support outside this newlib configuration, and wrapper `DEFINE_*` macros.

## Integration Points
Small wrapper files such as `callocr.c`, `cfreer.c`, and `freer.c` include this file with one `DEFINE_*` macro. In non-`SEPARATE_OBJECTS` builds it can emit the complete allocator. Public `malloc` APIs call these reentrant implementations.

## Risks
This code is sensitive to chunk-header corruption, integer overflow, alignment assumptions, foreign `sbrk` calls, and lock correctness. The comment notes `memalign` expects power-of-two alignment. Configuration switches such as `_NANO_MALLOC`, `MALLOC_PROVIDED`, `MORECORE_CLEARS`, and mmap support substantially change behavior.

## Test/Build Signals
Allocator tests should cover allocation/free/reuse, coalescing, realloc growth/shrink/move, calloc overflow and zeroing, memalign alignment, mallinfo/mallopt counters, trimming, and multi-threaded lock use. Build signals include correct wrapper object generation for regular versus nano malloc configurations.
