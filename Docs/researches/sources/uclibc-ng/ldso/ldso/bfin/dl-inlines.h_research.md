# Research: sources/uclibc-ng/ldso/ldso/bfin/dl-inlines.h

## Purpose
Adds Blackfin-specific FDPIC inline helpers, mainly for mapping and unmapping special L1/L2 SRAM segments while reusing generic FDPIC load-address support.

## Important APIs/Data Structures
Defines `__dl_loadaddr_unmap`, `__dl_is_special_segment`, `and __dl_map_segment. It uses struct elf32_fdpic_loadaddr`, `struct elf32_fdpic_loadseg`, `struct funcdesc_ht`, `Blackfin ELF flags such as EF_BFIN_CODE_IN_L1 and EF_BFIN_DATA_IN_L1`, `and SRAM helpers _dl_sram_alloc`, `_dl_sram_free`, `and _dl_dma_memcpy`.

## Control Flow
The generic FDPIC header is included after overriding `__dl_loadaddr_unmap`. Segment classification checks `PT_LOAD`, e_flags, permissions, and known SRAM virtual addresses. Mapping code copies executable text into L1 instruction SRAM or data into L1/L2 SRAM, falling back to generic mapping when the segment is not special.

## Dependencies
Depends on `bfin_sram.h`, FDPIC inline helpers, mmap/pread wrappers, and Blackfin-specific kernel SRAM syscalls.

## Integration Points
Referenced through `DL_IS_SPECIAL_SEGMENT`, `DL_MAP_SEGMENT`, `and DL_LOADADDR_UNMAP` from the loader mapping path.

## Risks
Special memory regions are hardcoded and must match GNU ld and kernel conventions. SRAM allocation failure returns `NULL`, causing DSO mapping failure. Incorrect segment classification could leak or unmap non-SRAM memory incorrectly.

## Test/Build Signals
Build requires Blackfin SRAM constants and syscall wrappers. Runtime signals include successful loading/unloading of FDPIC DSOs with L1/L2 placement flags and correct cleanup of SRAM-backed segments.
