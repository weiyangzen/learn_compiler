# Research: sources/newlib-cygwin/libgloss/mips/boot/init_l23caches.S

## Purpose
Runtime initialization for Config2-described MIPS L2/L3 caches.

## Important APIs/Data Structures
Exports `__init_l23cache`. Uses CP0 `Config2`, `Config3`, `Config4`, `Config5`, `TagLo` select 4, and secondary/tertiary cache operations.

## Control Flow
Checks whether memory-mapped L2 cache configuration exists; if so, reports UHI failure because this file handles Config2-style caches. Otherwise it decodes L2 and L3 line size, set count, and associativity from `Config2`, then invalidates each cache with `Index_Store_Tag_S` or `Index_Store_Tag_T`.

## Dependencies
Depends on MIPS CP0 cache geometry fields, cache op constants, and UHI failure signaling.

## Integration Points
Called during MIPS boot on systems with Config2 secondary/tertiary cache descriptions.

## Risks
Using this on CM3 memory-mapped L2 hardware is a configuration error. Geometry decoding must match the core's Config2 encoding.

## Test/Build Signals
Config2 L2/L3 systems should return after tag invalidation; CM3-style systems should trigger UHI reason 1.
