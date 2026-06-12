# Research: sources/newlib-cygwin/libgloss/or1k/caches-asm.S

## Purpose
Implements OR1K cache initialization and public cache control routines.

## Important APIs/Data Structures
Exports `_or1k_cache_init`, `or1k_icache_enable`, `or1k_icache_disable`, `or1k_icache_flush`, `or1k_dcache_enable`, `or1k_dcache_disable`, and `or1k_dcache_flush`. Uses UPR, SR, ICCFGR/DCCFGR, ICBIR, and DCBIR SPR constants.

## Control Flow
`_or1k_cache_init` checks whether instruction and data caches are present, disables each cache, computes block size and set count from configuration registers, invalidates each block, and reenables the cache. Public helpers set or clear SR cache bits or write a supplied address to the invalidate register.

## Dependencies
Depends on `include/or1k-asm.h` delay macros and `include/or1k-sprs.h` SPR definitions.

## Integration Points
Called early by `crt0.S` before stack setup and exposed through prototypes in `or1k-support.h`.

## Risks
Cache geometry calculations are architecture-specific and use scratch registers before a normal C stack exists. A D-cache set-count expression references the instruction-cache NCS mask, which may be intentional due shared layout or a latent typo.

## Test/Build Signals
Build in all delay-slot modes. Hardware/simulator tests should boot with and without cache units present and call each public flush/enable/disable helper.
