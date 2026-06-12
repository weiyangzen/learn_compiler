# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_size_cache.c

## Purpose
Discovers and caches MIPS cache geometry for primary and higher-level caches without reinitializing caches.

## Important APIs/data structures
Defines global geometry variables for I, D, S, and T caches and exports `mips_size_cache`. Uses weak external `__cache_size_hook` for secondary cache discovery.

## Control flow
If I-cache size is already positive, it returns. Otherwise it checks Config0 for Config1 presence, decodes I-cache and D-cache line size, associativity, and sets-per-way from Config1, stores global geometry, then calls `__cache_size_hook`.

## Dependencies
Depends on `cache.h` for CP0 accessors and Config masks.

## Integration points
All clean, flush, lock, and sync helpers call this before cache operations. Board-specific code can override the hook for L2 cache sizing.

## Risks
Using `mips_icache_size > 0` as the initialized sentinel means a CPU with no I-cache may recompute on every call. Geometry must match CP0 encodings for the CPU generation.

## Test/build signals
Run on targets with I/D caches, missing I-cache, and secondary cache variants. Inspect global values after first and repeated calls.
