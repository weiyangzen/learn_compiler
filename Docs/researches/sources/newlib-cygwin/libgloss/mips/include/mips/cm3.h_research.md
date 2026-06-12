# Research: sources/newlib-cygwin/libgloss/mips/include/mips/cm3.h

## Purpose
Defines CM3 Global Configuration Register offsets and bitfields used for memory-mapped L2 cache support.

## Important APIs/data structures
Provides CMGCR base shifts, offsets such as `GCR_L2_CONFIG`, `GCR_L2_RAM_CONFIG`, `GCR_TAG_ADDR`, and L2 field masks/shifts for existence, LRU/tag/ECC write enable, bypass, sets, line size, and associativity.

## Control flow
No runtime control flow; this is a constants header.

## Dependencies
No includes. It is consumed by code that already knows how to access CM GCR space.

## Integration points
Used by `hal/cache.h` and `mips_cm3_l2size.c` to decode memory-mapped L2 configuration.

## Risks
Register offsets and field definitions must match the CM3 hardware documentation. Wrong masks lead to incorrect cache sizing or unsafe register access.

## Test/build signals
Build validation is include compatibility. Runtime validation is comparing decoded L2 cache geometry against known CM3 register values.
