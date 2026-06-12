# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_clean_cache.c

## Purpose
Range-based cache writeback/invalidate helpers for instruction, data, and secondary caches.

## Important APIs/data structures
Exports `mips_clean_cache`, `mips_clean_icache`, `mips_clean_dcache`, and `mips_clean_dcache_nowrite`. Uses global cache geometry from `mips_size_cache` and cache operation codes such as `Hit_Writeback_Inv_D`.

## Control flow
Each function first sizes caches, then conditionally iterates over the requested range for present cache levels using `mips_cache_op`, and finishes with `mips_sync`.

## Dependencies
Depends on `<mips/hal.h>` and internal `cache.h`.

## Integration points
Used by runtime code that modifies memory or code and needs coherent caches without flushing the whole cache.

## Risks
`mips_clean_dcache_nowrite` is explicitly safe only for fully cache-line-aligned regions; otherwise dirty partial lines may be lost. Correctness depends on accurate cache geometry.

## Test/build signals
Runtime tests should cover unaligned clean/writeback paths, aligned no-write invalidation, and systems with absent I, D, or secondary caches.
