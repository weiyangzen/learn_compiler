# Research: sources/newlib-cygwin/libgloss/mips/boot/init_tlb.S

## Purpose
Runtime boot code for discovering and invalidating the active MIPS TLB before the program starts. It supports CPUs with no MMU, fixed/BAT translation, standard TLBs, dual VTLB/FTLB designs, Config4 invalidation modes, and optional XPA enablement.

## Important APIs/data structures
Exports `__tlb_size`, `__tlbinvalall`, and `__init_tlb`. The data model is CP0 state: `Config`, `Config1`, `Config3`, `Config4`, `EntryHi`, `EntryLo0/1`, `PageMask`, `Index`, and `PageGrain`. It also treats linker symbols such as `__enable_xpa` and `__tlb_stride_length` as configuration values.

## Control flow
`__init_tlb` rejects non-TLB translation modes, optionally enables `PageGrain.ELPA`, calls `__tlbinvalall`, and clears `PageMask`. `__tlbinvalall` chooses between `tlbinvf`, EHINV writes, hardware invalidation, or legacy EntryHi probing based on Config4 fields. `__tlb_size` computes total entries and FTLB sets from CP0 Config fields.

## Dependencies
Depends on `<mips/regdef.h>`, `<mips/cpu.h>`, `<mips/asm.h>`, ISA revision conditionals, and assembler support for EVA/XPA instructions.

## Integration points
Called by reset startup code after cache and CP0 setup. The HAL C TLB code mirrors this logic for runtime services.

## Risks
Incorrect Config bit interpretation can invalidate too few TLB entries or execute unsupported instructions. XPA paths depend on CP0 high-half behavior and hazard barriers. The symbol-address test for `__enable_xpa` is linker-contract sensitive.

## Test/build signals
Build requires a MIPS assembler accepting CP0, EVA, and optional XPA directives. Useful validation is booting on standard TLB, dual TLB, no-TLB, and XPA targets and confirming no stale mappings remain.
