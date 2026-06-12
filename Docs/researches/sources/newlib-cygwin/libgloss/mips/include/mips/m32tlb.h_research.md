# Research: sources/newlib-cygwin/libgloss/mips/include/mips/m32tlb.h

## Purpose
Declares MIPS32 TLB management functions for probing, reading, writing, invalidating, and rewriting TLB entries.

## Important APIs/Data Structures
Defines `tlbhi_t` and `tlblo_t` as `unsigned int`. Declares `mips_tlb_size`, `mips_tlbinval`, `mips_tlbinvalall`, `mips_tlbri2`, `mips_tlbwi2`, `mips_tlbwr2`, `mips_tlbprobe2`, and `mips_tlbrwr2`.

## Control Flow
The header validates the target with `#if __mips != 32 && __mips != 64`, includes base no-TLB address helpers, and then exposes C prototypes when not assembling.

## Dependencies
Includes `<mips/notlb.h>`. It depends on `__mips`, C++ linkage guards, and `_MIPS_M32TLB_NOMIPS16` for MIPS16 exclusion.

## Integration Points
`m32c0.h` includes this file for the MIPS32 MMU interface. Platform code can call these functions when setting up mappings or invalidating stale translations.

## Risks
Only prototypes are present here; implementations must honor the same EntryHi/EntryLo/PageMask contract. Misuse can invalidate executable mappings or create duplicate TLB entries.

## Test/Build Signals
Link tests should confirm implementations are present. Runtime signals include TLB size reporting, probe miss returning `-1`, read/write round trips for a known index, and full invalidation behavior.
