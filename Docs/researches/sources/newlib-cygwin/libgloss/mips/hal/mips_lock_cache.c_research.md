# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_lock_cache.c

## Purpose
Cache line locking helpers for D-cache, I-cache, and secondary cache.

## Important APIs/data structures
Exports `mips_lock_dcache`, `mips_lock_icache`, and `mips_lock_scache`. Uses cache geometry globals and fetch-lock cache operation codes.

## Control flow
Each function sizes caches, checks the relevant line size is present, applies `mips_cache_op` over the requested region with a fetch-lock operation, and synchronizes.

## Dependencies
Depends on internal `cache.h` and MIPS cache instruction support.

## Integration points
Used by low-level code that wants critical data or instructions resident in cache.

## Risks
The file warns that subsequent whole-cache flushes will flush locked data too, so callers should use clean routines instead. Locking semantics vary by CPU and cache level.

## Test/build signals
Runtime validation needs hardware supporting cache locking. Tests should verify lock operations do not fault and that subsequent code avoids whole-cache flush paths.
