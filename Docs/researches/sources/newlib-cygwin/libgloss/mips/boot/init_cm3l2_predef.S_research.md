# Research: sources/newlib-cygwin/libgloss/mips/boot/init_cm3l2_predef.S

## Purpose
Predefined-constant CM3 L2 cache initialization for MIPS boot.

## Important APIs/Data Structures
Exports `__init_l23cache` and `__init_l23cache_cached`. Requires `C0_CMGCRBASE_VALUE` and `GCR_L2_CONFIG_VALUE`; computes `C0_CMGCRBASE_ADDR`, `SLINE_SIZE`, `SSET_SIZE`, and `SASSOC`.

## Control Flow
Writes GCR L2 config with bypass set, then later initializes tags using compile-time geometry and restores the configured L2 settings without bypass.

## Dependencies
Depends on `predef.h`, `<mips/cm3.h>`, and memory-mapped GCR register layout.

## Integration Points
Used by statically generated boot flows for CM3 L2 cache systems.

## Risks
Compile-time `#error` enforces required predefs. If values are stale, cache operations target the wrong geometry/base.

## Test/Build Signals
Compile should fail when required predefs are missing; matching hardware should boot with L2 enabled after initialization.
