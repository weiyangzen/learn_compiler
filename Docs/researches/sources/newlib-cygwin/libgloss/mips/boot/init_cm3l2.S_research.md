# Research: sources/newlib-cygwin/libgloss/mips/boot/init_cm3l2.S

## Purpose
Runtime initialization for CM3 memory-mapped MIPS L2 cache.

## Important APIs/Data Structures
Exports `__init_l23cache` and `__init_l23cache_cached`. Uses `C0_CMGCRBASE`, GCR L2 configuration registers, tag registers, and CM3 base address aliases.

## Control Flow
`__init_l23cache` verifies memory-mapped L2 configuration exists, reports UHI failure if the wrong cache model is present, computes GCR base, and sets L2 bypass mode. `__init_l23cache_cached` computes L2 geometry from GCR, clears tag/ECC/data registers, invalidates L2 tags with `Index_Store_Tag_S`, then clears bypass to enable the cache.

## Dependencies
Depends on `<mips/cm3.h>`, CP0 CMGCRBase, GCR memory map, and UHI failure signaling.

## Integration Points
Used when CM3-style memory-mapped L2 support is built into MIPS boot code.

## Risks
Supplying this code for a Config2-style L2 triggers boot failure. Incorrect CMGCR base or GCR bitfields can disable or corrupt cache initialization.

## Test/Build Signals
CM3 L2 systems should enter bypass then enable after tag initialization; non-CM3 systems should report UHI reason 1 if misconfigured.
