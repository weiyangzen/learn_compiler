# Research: sources/newlib-cygwin/libgloss/mips/boot/init_caches.S

## Purpose
Runtime-detected MIPS L1 instruction/data cache initialization and KSEG0 cacheability setup.

## Important APIs/Data Structures
Exports `__init_icache`, `__init_dcache`, and `__change_k0_cca`. Uses CP0 `Config`/`Config1`, `TagLo`, `TagHi`, cache operation constants, and temporary register aliases.

## Control Flow
Each cache initializer reads line size, set count, and associativity from `Config1`, computes total cache bytes, clears tag registers, and loops over KSEG0 addresses issuing `Index_Store_Tag_I` or `Index_Store_Tag_D`. `__change_k0_cca` writes the K0 cache coherency attribute to noncoherent cacheable.

## Dependencies
Depends on `<mips/regdef.h>`, `<mips/cpu.h>`, `<mips/asm.h>`, and cache instruction availability.

## Integration Points
Called during MIPS boot before executing cached code or entering C runtime.

## Risks
Must execute from an address range safe for cache reconfiguration. Incorrect Config1 decoding can under/overrun cache operations.

## Test/Build Signals
Boot should proceed with clean L1 caches; cache diagnostics should not see stale tags after initialization.
