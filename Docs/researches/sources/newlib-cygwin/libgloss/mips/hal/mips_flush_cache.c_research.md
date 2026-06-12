# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_flush_cache.c

## Purpose
Whole-cache writeback/invalidate helpers for MIPS instruction, data, and secondary caches.

## Important APIs/data structures
Exports `mips_flush_cache`, `mips_flush_dcache`, and `mips_flush_icache`. Uses global cache sizes and line sizes from `mips_size_cache` and index cache operation codes.

## Control flow
Each function computes cache geometry, performs index operations over KSEG0 for present cache levels, synchronizes before secondary cache operations where needed, and ends with `mips_sync`.

## Dependencies
Depends on internal `cache.h`, `KSEG0_BASE`, and cache instruction support.

## Integration points
Used by board support, monitor compatibility code, and applications needing global cache maintenance.

## Risks
Index operations over `KSEG0_BASE` assume conventional cache indexing and sufficient mapped address coverage. Comments in lock-cache code warn that flushing can evict locked lines.

## Test/build signals
Runtime tests should verify dirty data reaches memory, I-cache invalidation sees modified code, and absent cache levels are skipped cleanly.
