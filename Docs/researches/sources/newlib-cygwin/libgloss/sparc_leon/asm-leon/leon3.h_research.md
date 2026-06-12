# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leon3.h

## Purpose
- Provides LEON3-specific PSR/cache helpers and cache-control ASI definitions.

## Important APIs/Data Structures
- Defines `sparc_leon23_get_psr`, `sparc_leon23_get_psr_version`, `LEON_ISLEON2`, `LEON_ISLEON3`, `sparc_leon3_get_dcachecfg`, `sparc_leon3_enable_snooping`, `sparc_leon3_disable_cache`, and `sparc_leon3_dcache_flush`.

## Control Flow
- Inline assembly reads `%psr`, loads/stores system-control ASIs, and uses `flush` plus data-cache flush ASI stores.

## Dependencies
- Depends on LEON3 ASI encodings and is only available to C compilation units, not assemblers.

## Integration Points
- Included by `leon.h` and any C code that needs cache or CPU-version handling.

## Risks
- ASI operations are privileged and hardware-specific; running them on the wrong core version can trap or leave caches incoherent.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
