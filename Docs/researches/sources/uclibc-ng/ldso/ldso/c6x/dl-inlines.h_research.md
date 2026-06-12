# Research: sources/uclibc-ng/ldso/ldso/c6x/dl-inlines.h

## Purpose
Provides C6X DSBT load-address helper functions for determining mapped segments, allocating load maps, updating mapping records, and unmapping loaded DSOs.

## Important APIs/Data Structures
Defines `__dl_addr_in_loadaddr`, `__dl_init_loadaddr`, `__dl_init_loadaddr_hdr`, `__dl_update_loadaddr_hdr`, `and __dl_loadaddr_unmap. Uses struct elf32_dsbt_loadaddr`, `struct elf32_dsbt_loadmap`, `and struct elf32_dsbt_loadseg`.

## Control Flow
The loader first counts `PT_LOAD` headers and allocates a DSBT load map. Each mapped segment is appended with runtime address, virtual address, and memory size. Remapping replaces an existing entry and unmaps the old segment. Unmap walks every segment and frees the load map.

## Dependencies
Depends on `_dl_malloc`, `_dl_free`, `_dl_munmap`, `_dl_exit`, ELF program headers, and optional debug printing.

## Integration Points
Used through C6X `dl-sysdep.h macros for DL_INIT_LOADADDR`, `DL_INIT_LOADADDR_HDR`, `DL_UPDATE_LOADADDR_HDR`, `DL_LOADADDR_UNMAP`, `and DL_ADDR_IN_LOADADDR`.

## Risks
Segment replacement matches only by `p_vaddr` and `p_memsz`; unexpected duplicate headers would be ambiguous. Allocation failure exits the loader immediately.

## Test/Build Signals
Build requires DSBT ELF structs. Runtime signals are correct address relocation through `__reloc_pointer`, successful DSO unload, and debug output showing mapped segment records.
