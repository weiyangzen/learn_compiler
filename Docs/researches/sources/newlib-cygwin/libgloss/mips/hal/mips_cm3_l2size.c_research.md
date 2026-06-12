# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_cm3_l2size.c

## Purpose
Overrides the default cache-size hook to calculate L2 cache geometry from CM3 memory-mapped global configuration registers.

## Important APIs/data structures
Exports `__cache_size_hook`. Reads `CMGCRBase` and `GCR_L2_CONFIG`, then updates `mips_scache_linesize`, `mips_scache_ways`, and `mips_scache_size`.

## Control flow
If Config3/4/5 do not indicate a memory-mapped L2 controller, it delegates to `__def_cache_size_hook`. Otherwise it computes the CM GCR base, reads L2 config, exits if no cache line size exists, converts encoded line size, sets per-way set count, applies associativity, and stores total size.

## Dependencies
Depends on `cache.h` and CM3 constants from `<mips/cm3.h>`.

## Integration points
Linked instead of the weak default hook when CM3 L2 support is available.

## Risks
The base address calculation ORs with `0xB0000000UL`, assuming a specific uncached segment mapping. Memory-mapped register access must be valid before cache management uses it.

## Test/build signals
Validation requires a CM3-capable target with Config5 L2C set and known GCR values, plus fallback testing on targets without memory-mapped L2.
