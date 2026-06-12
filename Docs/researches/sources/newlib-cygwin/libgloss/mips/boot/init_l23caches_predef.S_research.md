# Research: sources/newlib-cygwin/libgloss/mips/boot/init_l23caches_predef.S

## Purpose
Predefined-constant initialization for Config2-style MIPS L2/L3 caches.

## Important APIs/Data Structures
Conditionally exports `__init_l23cache` and `__init_l23cache_cached`. Uses predef constants `SLINE_ENC`, `TLINE_ENC`, `SLINE_SIZE`, `TLINE_SIZE`, `STOTAL_BYTES`, and `TTOTAL_BYTES`.

## Control Flow
At compile time rejects `MEM_MAPPED_L2C`. For present secondary and tertiary caches, loops over KSEG0 address ranges and issues multiple `Index_Store_Tag_S` or `Index_Store_Tag_T` operations per iteration. The cached follow-up routine is a no-op return.

## Dependencies
Depends on `predef.h`, MIPS ISA revision displacement limits, and Config2-style cache operations.

## Integration Points
Used by statically generated boot code for known non-CM3 L2/L3 cache geometries.

## Risks
Predefined geometry must match hardware. Function emission is conditional; if no secondary cache is defined, expected symbols may be absent depending on build assumptions.

## Test/Build Signals
Build should fail if memory-mapped L2 predefs are mixed with this file. Boot cache tests should see L2/L3 tags invalidated.
