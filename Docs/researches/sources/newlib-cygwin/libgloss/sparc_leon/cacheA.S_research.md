# Research: sources/newlib-cygwin/libgloss/sparc_leon/cacheA.S

## Purpose
- Exports LEON cache flush entry points implemented with SPARC/LEON ASI operations.

## Important APIs/Data Structures
- Defines `sparc_leon23_cache_flush`, `sparc_leon23_icache_flush`, `sparc_leon23_dcache_flush`, and LEON3 aliases.

## Control Flow
- The routines execute instruction flush and LEON data-cache flush ASI stores, then return to the caller.

## Dependencies
- Depends on `_leon_version` for compatibility context and on LEON cache ASI encodings.

## Integration Points
- Used by low-level code after changing trap vectors or memory that must be visible to instruction/data fetch.

## Risks
- Cache flush operations are privileged and hardware-specific; wrong ASIs can be ineffective or trap.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
