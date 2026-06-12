# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_tlb.c

## Purpose
MIPS32 TLB management helpers plus shared full-TLB sizing and invalidation implementations used by both MIPS32 and MIPS64 aliases.

## Important APIs/data structures
Exports `mips_tlbwi2`, `mips_tlbwr2`, `mips_tlbrwr2`, `mips_tlbri2`, `mips_tlbprobe2`, `mips_tlbinval`, `mips_tlb_size`, `mips_tlbinvalall`, and aliases `m64_tlb_size`/`m64_tlbinvalall`. Uses CP0 EntryHi/Lo/PageMask/Index and Config-derived MMU geometry.

## Control flow
Individual helpers set CP0 TLB registers with hazards, write/probe/read entries, and restore EntryHi. Full invalidation computes entry/set counts, then selects hardware `tlbinvf`, software FTLB walk, EHINV writes, or legacy probe-and-overwrite invalidation.

## Dependencies
Depends on `cache.h`, `<mips/hal.h>`, `<mips/m32tlb.h>`, Config masks, and linker symbol `__tlb_stride_length`.

## Integration points
Public HAL TLB API for runtime mapping code and cache/MMU initialization.

## Risks
The legacy invalidation test `if (mips32_getindex () == 0) continue;` is notable because negative probe miss values are normally tested differently; this deserves hardware validation. TLB operations are highly hazard-sensitive.

## Test/build signals
Test probe/read/write/invalidate on mapped and unmapped entries, full invalidation on standard and dual TLBs, and ISA revision differences.
