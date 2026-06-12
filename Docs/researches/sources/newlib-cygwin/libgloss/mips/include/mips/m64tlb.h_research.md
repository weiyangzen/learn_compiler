# Research: sources/newlib-cygwin/libgloss/mips/include/mips/m64tlb.h

## Purpose
Declares MIPS64/XPA TLB management APIs using 64-bit TLB entry types.

## Important APIs/Data Structures
Defines `tlbhi64_t` and `tlblo64_t` as `unsigned long long`. Declares `m64_tlb_size`, `m64_tlbinval`, `m64_tlbinvalall`, `m64_tlbri2`, `m64_tlbwi2`, `m64_tlbwr2`, `m64_tlbprobe2`, and `m64_tlbrwr2`.

## Control Flow
Like the 32-bit TLB header, it validates `__mips`, includes `notlb.h`, and exposes prototypes outside assembler mode. No implementation is present.

## Dependencies
Depends on `<mips/notlb.h>`, the compiler target level, and non-MIPS16 attributes for callable TLB support routines.

## Integration Points
Included by `m64c0.h` as the MIPS64 MMU interface. It is the declaration contract for 64-bit HAL memory-management code.

## Risks
64-bit EntryHi/EntryLo/PageMask values can be truncated if callers mix this API with `m32tlb.h` types. Incorrect page-mask handling can break XPA or large physical address mappings.

## Test/Build Signals
Link and runtime tests should cover TLB probe/write/read/invalidations using 64-bit addresses and verify ABI calling conventions for `unsigned long long` parameters.
